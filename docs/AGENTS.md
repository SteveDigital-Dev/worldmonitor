> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# docs/AGENTS.md

## Purpose

Mintlify documentation site for WorldMonitor, proxied through Vercel at `/docs`. Contains MDX pages covering architecture, data sources, endpoint guides, API reference, and health endpoints.

## Key Files

- `adding-endpoints.mdx` — step-by-step guide for adding new API endpoints
- `agent-discovery.mdx` — agent discovery documentation
- `architecture.mdx` — design philosophy and decisions
- `data-sources.mdx` — catalog of all 30+ external data sources
- `health-endpoints.mdx` — health endpoint reference
- `api/` — OpenAPI reference pages

## Rules

- Internal doc links must be root-relative with no `.md`/`.mdx` extension (e.g., `/configuration`).
- Anchors: avoid em dashes and apostrophes in headings — they break Mintlify anchor links.
- MDX lint runs in pre-push hook — fix any MDX errors before pushing.
- Documentation content must be generic; no personal device names, hostnames, or live config values.
