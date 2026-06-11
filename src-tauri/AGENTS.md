> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Update After Editing:** If you add a sidecar module or Tauri capability, note it here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# src-tauri/AGENTS.md

## Purpose

Tauri desktop shell for WorldMonitor. Wraps the SPA in a native app (Rust + Tauri v2) with a bundled Node.js sidecar that provides a local API server for offline/desktop operation.

## Key Files

- `tauri.conf.json` — main Tauri configuration
- `tauri.finance.conf.json`, `tauri.tech.conf.json` — variant-specific Tauri configs
- `Cargo.toml` — Rust dependencies
- `src/` — Rust Tauri source
- `build.rs` — Rust build script
- `capabilities/` — Tauri capability permissions (security boundary)

## Sidecar (`sidecar/`)

- `local-api-server.mjs` — Node.js sidecar local API server entry
- `local-api-server.test.mjs` — sidecar tests
- `node/` — sidecar Node.js deps
- `package.json` — sidecar package

## Rules

- Desktop builds must run locally on the Mac — do not rebuild via SSH.
- Capabilities in `capabilities/` define the Tauri security boundary; changes require deliberate review.
- Sidecar is tested with `npm run test:sidecar`; run this before sidecar changes.
- Tauri desktop builds are triggered via GitHub Actions (`build-desktop.yml`); do not manually package for release without following the release checklist.
- Do not change `tauri.conf.json` bundle identifiers without updating all three variant configs in sync.
