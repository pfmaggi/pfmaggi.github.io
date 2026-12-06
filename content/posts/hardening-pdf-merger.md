---
title: "Hardening a Tiny Client-Side Web App"
description: "How I applied defense-in-depth to a small browser-only PDF interleaving utility using rootless Podman, pnpm supply-chain controls, strict CSP, and split-privilege GitHub Actions."
date: '2026-12-06'
draft: false
tags: [ Security, Podman, Linux, Web, Automation ]
math: false
toc: true
---

I recently spent some time with [Google's Antigravity](https://antigravity.google/) converting an old Python CLI tool of mine into a client-side web app. [PDF Merger](/projects/pdf-merger/) solves one specific annoyance: taking the front pages and reversed back pages from a single-sided Automatic Document Feeder (ADF) scanner and interleaving them into a single, properly ordered PDF. The source code lives on [GitHub](https://github.com/pfmaggi/pdf-merger).

The app itself is small: [TypeScript](https://www.typescriptlang.org/), [Vite](https://vite.dev/), [Tailwind CSS v4](https://tailwindcss.com/), and [`pdf-lib`](https://pdf-lib.js.org/), compiled into a static bundle hosted on Cloudflare Workers Static Assets at [pdf-merger.pietromaggi.com](https://pdf-merger.pietromaggi.com/).

Why put real security work into a single-purpose static web app? For me, it came down to two things:

1. **What the app touches.** My family and I use it on personal, sensitive documents: tax forms, contracts, and medical records. "100% client-side" is a promise, and a single compromised dependency or stray network request breaks it.
2. **What builds the app.** Even a modest modern frontend pulls in a deep tree of npm packages for bundling and styling. Running `npm install` directly on my personal machine means trusting every package and transitive build script with access to `~/.ssh`, browser profiles, and local credentials.

So I treated this small project as a testbed for a practical defense-in-depth setup that I can actually live with day to day.

## My Threat Model

> Third-party JavaScript should only run inside a rootless container with no network, read-only code and dependencies, and no host secrets. Once built, the browser app shouldn't be able to phone home even if something slipped through.

The setup breaks down into four layers, each with its own clear limits.

## Layer 1: Package Manager & Supply-Chain Discipline

At the package-manager layer, I configure `pnpm` to block the most common npm supply-chain attacks by default:

- **SHA-512-pinned `pnpm`**: `package.json` declares `packageManager` with an exact version and SHA-512 hash. The [`Containerfile`](https://github.com/pfmaggi/pdf-merger/blob/main/Containerfile) (used both locally and in CI) downloads that exact tarball from the registry and verifies its `sha512sum` before extracting it, so Corepack never needs to fetch anything at runtime under a read-only root filesystem.
- **No install-time scripts**: `.npmrc` sets `ignore-scripts=true` and `manage-package-manager-versions=false`, and `pnpm-workspace.yaml` keeps an empty `onlyBuiltDependencies: []`. Neither direct nor transitive packages can execute shell scripts during `pnpm install`. Of course, Vite, Tailwind, and prebuilt native binaries (Rolldown, Lightning CSS, Tailwind Oxide, and TypeScript 7's native compiler) still run during builds and tests. That is what Layer 2 isolates.
- **7-day release cooldown**: `pnpm-workspace.yaml` sets `minimumReleaseAge: 10080` (7 days) when resolving new versions in `make lock`. Most compromised npm releases are caught and unpublished within hours or a few days. `.github/dependabot.yml` mirrors this with a 7-day cooldown for npm dependencies (both the app and the `/deploy` tooling) and for GitHub Actions, while ignoring major bumps on `@types/node` so my types stay aligned with Node 24. A 7-day window won't catch a long-dormant backdoor, and Dependabot intentionally skips cooldowns for security advisories, so it is a useful friction layer with clear limits.
- **Automated vulnerability scanning**: A dedicated workflow runs a commit-pinned `google/osv-scanner-action` on pull requests, on pushes to `main`, and weekly via cron. One deliberate exception on the app side is `pdf-lib`, which hasn't had a release since 2021, so OSV-Scanner won't catch unfiled bugs there. For a pure-JS library running inside a Web Worker on my own scanned PDFs, I prefer frozen code over a fork with more transitive churn.

## Layer 2: Offline Builds in Rootless Podman

Every `typecheck`, `test`, and `build` runs through [`Makefile`](https://github.com/pfmaggi/pdf-merger/blob/main/Makefile) inside a digest-pinned `node:24-alpine` container under **rootless Podman**:

```makefile
HOST_UID := $(shell id -u)
HOST_GID := $(shell id -g)

PODMAN_COMMON := podman run --rm --pull=never --userns=keep-id --user $(HOST_UID):$(HOST_GID) \
	--cap-drop=ALL --security-opt=no-new-privileges \
	--read-only --tmpfs /tmp:rw,noexec,nosuid,nodev,size=512m \
	--env HOME=/tmp \
	--memory=2g --memory-swap=2g --pids-limit=512 \
	--workdir /app
```

On my Raspberry Pi 4, Node.js and `pnpm` are not installed on the host at all. On my ThinkPad X230, I still keep Node installed globally via `mise` for editor tooling like TypeScript's language server. There, the separation depends on habit: host `node_modules/` stays an empty mount point, and I run everything through `make` instead of calling `pnpm` or `npx` directly.

Here is how the container mounts and network rules fit together:

1. **Dependencies live in a Podman volume.** During `make typecheck`, `make test`, and `make build`, both the source tree (`/app:ro`) and the dependency volume (`/app/node_modules:ro`) are mounted read-only, and the container runs with `--network=none`.
2. **Only `pnpm` touches the network.** `make install` and `make lock` use `--network=slirp4netns:allow_host_loopback=false` (blocking access to host `localhost` services), while `ignore-scripts=true` keeps package lifecycle scripts from running while the network is up.
3. **`make lock` protects the working tree and `.git/`.** Updating `pnpm-lock.yaml` is the only target that mounts `/app:rw`. Even then, `.git/` is mounted read-only (`-v "$(CURDIR)/.git:/app/.git:ro"`) so nothing can edit `.git/config` or `.git/hooks` to run code on my machine the next time I use `git`. Before and after `pnpm` runs, the `Makefile` hashes every file outside `package.json` and `pnpm-lock.yaml` and fails if anything else changed.
4. **Only `dist/` is writable during a build.** Before `make serve` starts Python's static server on `127.0.0.1`, it runs `scripts/verify-dist.py` to make sure a poisoned build couldn't plant a symlink like `dist/key -> ~/.ssh/id_ed25519` for the host HTTP server to expose.

Running this across real Linux machines turned up three practical quirks.

First, `--userns=keep-id` maps your host UID into the container, but the process still runs as the image's `USER` (`node`, UID 1000) unless you also pass `--user $(HOST_UID):$(HOST_GID)`. That worked silently on my laptop (where my UID happens to be 1000) and immediately failed with `EACCES` on GitHub Actions runners (UID 1001) until I made `--user` explicit.

Second, on my ThinkPad running Ubuntu 26.04 with `kernel.apparmor_restrict_unprivileged_userns = 1`, installing `podman` and `slirp4netns` via `apt` (instead of Guix) meant Podman used Ubuntu's built-in AppArmor profiles and picked up native `overlay` storage automatically.

Third, my home router returns `NXDOMAIN` instead of `NODATA` for `AAAA` queries to `registry.npmjs.org`. That is harmless on glibc hosts, but fatal under Alpine's `musl` libc. Adding an optional `PODMAN_DNS` variable to the `Makefile` lets me override DNS without hardcoding public resolvers in the repo. Because Buildah appends the host resolver during `podman build` and `musl` only reads the first three (`MAXNS = 3`), passing three resolvers pushes the router out of the list. The small downside is that build-time DNS lookups go to public resolvers instead of my local network.

Keep in mind that rootless Podman is not a VM. With `--userns=keep-id`, a kernel or container-runtime escape would still land as my user UID, with access to `~/.ssh`. If I needed stronger host isolation, the next step would be gVisor (`runsc`) or a dedicated VM.

## Layer 3: Browser & Runtime Defense-in-Depth

Even with clean builds, I want the browser to enforce the "zero data uploaded" promise and stay responsive on broken files.

Everything is self-hosted. `pdf-lib` is bundled locally and lazy-loaded inside a dedicated Web Worker with a watchdog timer (60 seconds for inspection, 90 seconds idle during merges) so a malformed PDF can't leave the UI stuck forever. Tailwind CSS is compiled at build time, and there are no external CDNs, inline `<script>` blocks, `on*=` handlers, or `style=""` attributes.

Security headers are delivered through Cloudflare's `public/_headers` (HSTS, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and a restrictive `Permissions-Policy`), and the CSP is also mirrored in a `<meta>` tag so it applies during local `make serve` previews:

```text
default-src 'self'; script-src 'self'; worker-src 'self'; style-src 'self';
img-src 'self' data:; connect-src 'none'; object-src 'none';
base-uri 'none'; form-action 'none'; frame-ancestors 'none'
```

Together, `connect-src 'none'`, `img-src 'self' data:`, and `form-action 'none'` shut down the standard exfiltration paths (`fetch()`, `XMLHttpRequest`, `sendBeacon()`, tracking pixels, and form posts). CSP has real limits, though: a compromised script inside the bundle could still trigger a top-level `window.location` redirect, abuse WebRTC (`RTCPeerConnection`), or leak small amounts of data via DNS prefetch. Runtime CSP adds a useful second wall on top of supply-chain controls, but it cannot replace them.

Finally, [`scripts/verify-dist.py`](https://github.com/pfmaggi/pdf-merger/blob/main/scripts/verify-dist.py) (with its own unit test suite, `make test-verifier`) validates `dist/` before every local preview and in both CI jobs. It rejects symlinks and non-regular files, restricts `dist/` to an explicit allowlist (`index.html`, `_headers`, and `assets/*.{js,css}`, blocking planted files like `_redirects` or stray HTML pages), and parses `dist/index.html` with Python's `html.parser` to block forbidden tags (`<base>`, `<iframe>`, `<object>`, `<embed>`, `<meta http-equiv="refresh">`), inline code, dangerous URL schemes (`javascript:`, `data:`, `blob:`), and external links outside my two footer URLs. Crucially, it compares `dist/_headers` byte-for-byte against the committed `public/_headers` and validates the `<meta>` CSP against it, so a compromised build step cannot weaken the CSP and still pass. It does not inspect the compiled JS bundles themselves.

## Layer 4: Split-Privilege CI/CD

Making the repository public means untrusted pull requests can trigger CI. I also wanted the deployed bundle to come from the same hardened Podman build I run locally. In [`.github/workflows/ci-deploy.yml`](https://github.com/pfmaggi/pdf-merger/blob/main/.github/workflows/ci-deploy.yml), build execution and deployment credentials live in two separate jobs.

**`build-and-test`** runs on `ubuntu-24.04` for every push and `pull_request` (never `pull_request_target`) with `permissions: { contents: read }`, zero secrets, and every action pinned to a commit SHA. It runs the exact same `make` targets (`image`, `volume`, `install`, `typecheck`, `test`, `build`, `test-verifier`, `check-dist`) inside rootless Podman, with `pnpm`'s SHA-512 hash enforced via `Containerfile` and `--network=none` during code execution. Because the checkout is mounted read-only while Vite and TypeScript run, a compromised build step cannot edit `scripts/verify-dist.py` or `public/_headers` before verification runs on the runner. At the end, it uploads only `dist/`.

**`deploy`** runs only on `main`, behind a `main`-restricted GitHub Environment (`production`) that requires my manual approval. It runs zero app build tooling. Instead, it sparse-checks out only `deploy/` (`package.json`, `package-lock.json`, `.npmrc`), `public/_headers`, and `scripts/verify-dist.py`, downloads the `dist/` artifact, and re-runs `verify-dist.py` against the committed headers. It then installs a lockfile-pinned `wrangler` using `npm ci --ignore-scripts` (blocking `workerd` and `esbuild` `postinstall` scripts; the lockfile is updated via `make deploy-lock` with a 7-day cutoff and Dependabot). Only the final `wrangler deploy` step receives `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`, using a generated `wrangler.jsonc` with `workers_dev: false`, `preview_urls: false`, and the Worker name pulled from a GitHub Environment variable.

Three real limitations remain in CI/CD, and I am fine accepting them for a project of this size:

- **Confidentiality vs. integrity.** Fork PRs never reach `deploy`, and `build-and-test` holds no Cloudflare credentials, so secrets stay isolated. Integrity is harder: if a compromised build dependency ever landed on `main`, it could still inject malicious JS into `dist/assets/*.js`, because `dist/` has to be writable during `vite build`.
- **Trusting `wrangler` at deploy time.** Locking integrity hashes and disabling `postinstall` scripts closes the unpinned-install hole, but `wrangler` still runs its own JS alongside the Cloudflare token during upload. I am willing to trust Cloudflare's pinned CLI rather than maintain my own script for their three-step Direct Upload REST API.
- **Account-wide Cloudflare token scope.** Cloudflare's `Workers Scripts: Edit` permission applies to every Worker in the account (including this blog). Manual approval before every deploy and rotating the token periodically are enough for me here.

## Trade-offs & Takeaways

This is definitely more engineering than a small PDF utility strictly requires, yet once the `Containerfile`, `Makefile`, verifier, and workflow were in place, the day-to-day overhead turned out to be surprisingly low.

`make typecheck test build` is fast, completely offline, and runs the exact same container workflow on my laptop and in CI. On my ThinkPad with Vite 8, the production build itself finishes in under a second (excluding container startup), and `pnpm-lock.yaml` includes `linux-arm64` musl bindings for my Raspberry Pi.

The main friction is editor tooling. On a host with zero Node like the Pi, I give up TypeScript's language server in Emacs unless I wrap it inside the container. On my ThinkPad, keeping global Node in `mise` gives me editor support back, at the cost of sticking to `make` for everything in this repo.

For other developers, I also didn't want a Linux-only Podman setup to scare anyone away. Contributors on macOS or Windows naturally expect plain `pnpm` commands, so the public [README](https://github.com/pfmaggi/pdf-merger#readme) leads with standard `pnpm` instructions and presents the rootless Podman workflow as an optional hardened build path.

Next time I spin up a small browser utility, all of this (supply-chain controls, offline Podman `Makefile`, `dist/` verifier, and split-privilege deploy workflow) is ready to drop straight in as a template.
