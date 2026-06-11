> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# e2e/AGENTS.md

## Purpose

Playwright end-to-end test specs for WorldMonitor. Covers visual regression (golden screenshots per variant) and functional UI flows.

## Rules

- Run with `npm run test:e2e`.
- Visual regression uses golden screenshots per variant — update golden files intentionally, not accidentally.
- E2E tests require a running dev server; start with `npm run dev` before running locally.
- Do not add live network calls in E2E specs; mock external APIs.
