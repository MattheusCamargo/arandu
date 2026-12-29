# CLAUDE.md

Guidance for Claude Code, OpenCode, and Google Antigravity when working in **Arandu** (`v0.1.0`).

## Architecture

- `.agents/` — 20 agents, 337 curated open-source skills, 13 workflows, 7 rules (led by P0 `arandu-protocol.md`), 4 memory topics, and Antigravity runtime hooks/schemas.
- `cli/` — npm package `arandu` (Node >=18, ESM). Uses `.agents/.arandu/` metadata and `.arandu-backups/` backups.
- `web/` — docs site kept version-synced (`0.1.0`).

## Mandatory Governance (P0)

Always follow `.agents/rules/arandu-protocol.md`: dynamic minimal skill loading, `PRD.md` + `docs/adr/` as sources of truth, strict scope discipline, and reuse over invention.

## Commands

```bash
npm run generate:agents
npm run check:agents
npm run test:toolkit
npm run check:antigravity
npm run test:antigravity
npm run build:antigravity-plugin
npm run test:cli
```

Never hand-edit `manifest.json`, `manifest.lock.json`, or `DEPENDENCY_GRAPH.md`. Keep version (`0.1.0`) aligned across `package.json`, `cli/package.json`, `web/package.json`, their lockfiles, and `.agents/VERSION`.
