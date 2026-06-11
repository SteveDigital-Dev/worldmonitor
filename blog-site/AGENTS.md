> **DOX Core Contract**
> - **Read Before Editing:** Read this file and the root `AGENTS.md` before touching anything here.
> - **Hierarchy:** Root contract rules apply. Local rules below are additive.

# blog-site/AGENTS.md

## Purpose

Static blog source that is built into `public/blog/` during the main site build. Runs its own `postinstall` step on `npm install`.

## Rules

- Blog content is static — no dynamic data fetching at runtime.
- Built output lands in `public/blog/`; do not commit build artifacts from here.
- Run `npm install` from the root to trigger the blog postinstall step.
