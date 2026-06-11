> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Update After Editing:** If you add a new domain directory, note it in the index below.
> - **Hierarchy:** Root contract rules apply. These rules are stricter — they enforce Edge Function constraints.

# api/AGENTS.md

## Purpose

Vercel Edge Functions. Each file or subdirectory is a self-contained Edge Function deployed to Vercel. These run in a different runtime from `src/` and `server/` — isolation is mandatory.

## Domain Directories

`aviation/`, `climate/`, `conflict/`, `consumer-prices/`, `cyber/`, `data/`, `discord/`, `economic/`, `forecast/`, `health/`, `internal/`, `me/`, `news/`, `oauth/`, `referral/`, `scenario/`, `seismology/`, `skills/`, `thermal/`, `trade/`, `webcam/`, `youtube/`

## Shared Helpers (prefix `_`)

- `_api-key.js` — API key validation
- `_cors.js` — CORS headers
- `_crypto.js` — crypto helpers
- `_convex-error.js` — Convex error handling
- `bootstrap.js` — bulk data hydration endpoint
- `health.js` — `/api/health` endpoint
- `fwdstart.js` — forwarding/relay starter

## Hard Rules (enforced by CI and pre-push hook)

- Edge Functions are **plain JS only** — no TypeScript imports, no `../src/`, no `../server/`.
- Only same-directory `_*.js` helpers and npm packages may be imported.
- `fetch.bind(globalThis)` is BANNED — use `(...args) => globalThis.fetch(...args)`.
- Cannot use `node:http`, `node:https`, or `node:zlib`.
- Always include `User-Agent` header in server-side fetch.
- Yahoo Finance: stagger requests with 150ms delays.
- New data sources: wire bootstrap hydration in `bootstrap.js`.
- Test: `_api-key.test.mjs`, `_cors.test.mjs` validate helpers.
