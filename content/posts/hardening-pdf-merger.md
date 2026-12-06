---
title: "Hardening a Tiny Client-Side Web App: Rootless Podman, pnpm, CSP, and Split-Privilege CI/CD"
description: "How I applied defense-in-depth to a small browser-only PDF interleaving utility — keeping third-party JS tooling off my host machine, locking down the runtime CSP, and isolating deployment secrets in GitHub Actions."
date: '2026-12-06'
draft: true
tags: [ Security, Podman, Linux, Web, Automation ]
math: false
toc: true
---

I recently extracted [PDF Merger](/projects/pdf-merger/) — a small client-side utility that interleaves front and reversed back scans from a single-sided ADF scanner — out of a private utilities repository into a [public GitHub repository](https://github.com/pfmaggi/pdf-merger).

The app itself is tiny: TypeScript, Vite, Tailwind CSS v4, and `pdf-lib`, compiled into a static bundle hosted on Cloudflare Workers Static Assets at [pdf-merger.pietromaggi.com](https://pdf-merger.pietromaggi.com/).

You might reasonably ask: *why spend time hardening a 200-line static web app?*

Two reasons:

1. **What the app handles.** People use it on personal and sensitive documents — tax forms, contracts, medical records. "100% client-side" is a promise, and a single compromised dependency or stray external request breaks that promise.
2. **What builds the app.** Even a tiny modern frontend pulls in a deep tree of npm packages for bundling and styling. Running `npm install` directly on my personal machine means trusting every package and transitive build script with access to `~/.ssh`, browser profiles, and local credentials.

So I treated this small project as a testbed for a practical, layered defense-in-depth workflow.

## The Threat Model in One Sentence

> **Third-party JavaScript code should only ever execute inside a rootless container with no network, a read-only source tree, read-only dependencies, and no host secrets — and the built browser app should be unable to phone home even if something slipped through.**

That breaks down into four concrete layers.

---

## Layer 1: Package Manager & Supply-Chain Discipline

Before a container even starts, I want `pnpm` itself to reject the most common npm supply-chain attacks:

- **Pinned `pnpm` by SHA-512**: `package.json` declares `packageManager` with an exact version and SHA-512 hash. The local `Containerfile` downloads that exact tarball from the registry and verifies its `sha512sum` before extracting it, avoiding runtime Corepack downloads under a read-only rootfs.
- **No lifecycle scripts**: `.npmrc` sets `ignore-scripts=true` and `manage-package-manager-versions=false`, and `pnpm-workspace.yaml` keeps an empty `onlyBuiltDependencies: []`. Neither direct nor transitive packages get to execute arbitrary shell scripts during `install`.
- **7-day release cooldown**: `pnpm-workspace.yaml` sets `minimumReleaseAge: 10080` (7 days). Most compromised npm releases are discovered and unpublished within hours or a few days. `.github/dependabot.yml` mirrors this with `cooldown: { default-days: 7 }` for both `npm` and `github-actions`.
- **Automated vulnerability scanning**: A dedicated GitHub Actions workflow runs pinned `google/osv-scanner-action` on pull requests, pushes to `main`, and a weekly schedule.

---

## Layer 2: Offline Builds in Rootless Podman

On my Linux machines, Node.js and `pnpm` are not installed on the host at all. Every `typecheck`, `test`, and `build` runs via `Makefile` inside a digest-pinned `node:24-alpine` container under **rootless Podman**:

```makefile
PODMAN_COMMON := podman run --rm --pull=never --userns=keep-id \
	--cap-drop=ALL --security-opt=no-new-privileges \
	--read-only --tmpfs /tmp:rw,noexec,nosuid,nodev,size=512m \
	--env HOME=/tmp \
	--memory=2g --memory-swap=2g --pids-limit=512 \
	--workdir /app
```

A few details make this genuinely effective rather than security theater:

1. **Dependencies live in a Podman volume, not on the host.** `node_modules/` on the host stays an empty mount point. During `make typecheck`, `make test`, and `make build`, both the source tree (`/app:ro`) and the dependency volume (`/app/node_modules:ro`) are mounted **read-only**, and the container runs with `--network=none`.
2. **Only `pnpm` touches the network.** `make install` and `make lock` use `--network=slirp4netns:allow_host_loopback=false` (blocking access to host `localhost` services) while `ignore-scripts=true` ensures no third-party JS runs while the network is up.
3. **`make lock` checks for unexpected file tampering.** Updating `pnpm-lock.yaml` is the only target that mounts `/app:rw`. Before and after running `pnpm`, the `Makefile` snapshots SHA-256 hashes of every tracked/untracked project file outside `package.json` and `pnpm-lock.yaml` and fails if anything else was touched (catching attempts to plant `.dir-locals.el`, `Makefile` edits, or `.envrc` hooks).
4. **Validated `dist/` before serving.** `make build` mounts only `dist/` read-write. Before `make serve` starts Python's static server on `127.0.0.1`, `scripts/verify-dist.py` verifies `dist/` contains no symlinks or special files (so a poisoned build cannot plant `dist/key -> ~/.ssh/id_ed25519` for the host HTTP server to serve).

*(On Ubuntu 26.04 with `kernel.apparmor_restrict_unprivileged_userns = 1`, installing `podman` and `slirp4netns` via `apt` gives native kernel `overlay` support and proper Ubuntu AppArmor profiles right out of the box.)*

---

## Layer 3: Browser & Runtime Defense-in-Depth

Even with clean builds, the browser runtime enforces the "zero data uploaded" guarantee:

- **Zero external CDNs or inline code**: `pdf-lib` is bundled locally (lazy-loaded inside a dedicated Web Worker), Tailwind is compiled at build time, and there are no inline `<script>` blocks, `on*=` handlers, or `style=""` attributes.
- **Strict Content Security Policy**: Delivered both via `<meta http-equiv="Content-Security-Policy">` (so it applies even during local `make serve` testing) and Cloudflare's `public/_headers`:
  ```text
  default-src 'self'; script-src 'self'; worker-src 'self'; style-src 'self';
  img-src 'self' data:; connect-src 'none'; object-src 'none';
  base-uri 'none'; form-action 'none'; frame-ancestors 'none'
  ```
  `connect-src 'none'` is the centerpiece: even if a dependency tried to call `fetch()`, `XMLHttpRequest`, or `navigator.sendBeacon()`, the browser blocks it outright.
- **Build-time HTML verification**: `scripts/verify-dist.py` parses `dist/index.html` with Python's `html.parser` on every local preview and CI run. It rejects inline `<script>`/`<style>`, event handlers, `style=` attributes, `javascript:` URLs, and any external URL anywhere in the document **except** an explicit allowlist of `<a href>` footer links back to this site and GitHub.

---

## Layer 4: Split-Privilege CI/CD

Going from a private repository to a public one means untrusted pull requests can trigger CI. The GitHub Actions workflow splits untrusted execution from deployment secrets across two completely separate jobs:

1. **`build-and-test`** runs on every push and `pull_request` (never `pull_request_target`) with `permissions: { contents: read }`, **zero secrets**, and every third-party action pinned to a full commit SHA. It installs locked dependencies, runs `typecheck`, `test`, `build`, and `scripts/verify-dist.py`, and uploads only `dist/` as a build artifact.
2. **`deploy`** runs only on `main`, with `permissions: {}` and a `main`-restricted GitHub Environment (`production`). It **never checks out the repository and never runs `pnpm`**. It downloads only the static `dist/` artifact, re-verifies that `dist/` contains only regular files, generates `wrangler.jsonc` with `workers_dev: false` and `preview_urls: false` (pulling the Worker name from an environment variable), and deploys the static assets to Cloudflare Workers.

If a malicious PR or compromised dev dependency ever ran inside `build-and-test`, there are no Cloudflare credentials in that job to steal.

---

## Trade-offs & Takeaways

Is this overkill for a small weekend utility? Probably — if you only look at the app's line count.

In practice, though, the friction turned out to be surprisingly low once the `Containerfile`, `Makefile`, and workflow template were in place:

- **What feels great:** `make typecheck test build` is fast, completely offline, and reproducible across both my x86_64 ThinkPad and my arm64 Raspberry Pi.
- **What adds friction:** Because Node isn't on the host, editor LSPs like TypeScript's language server aren't running natively unless you wrap them in the container, and contributors on macOS or Windows naturally expect standard `pnpm` commands — which is why the public [README](https://github.com/pfmaggi/pdf-merger#readme) documents standard `pnpm` first and presents the rootless Podman workflow as an optional hardened path.

The nice part is that every piece here is reusable boilerplate. The next time I spin up a small browser utility, the supply-chain, container, CSP, and split-privilege deploy guardrails come along for free.
