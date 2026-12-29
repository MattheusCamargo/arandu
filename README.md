# Arandu

**Opinionated 360° software engineering framework for AI coding agents.**

*Arandu* (from Tupi-Guarani: wisdom, deep knowledge) turns `.agents/` into a disciplined, versioned workspace contract for **Google Antigravity**, **Claude Code**, and **OpenCode** with **337 audited open-source skills** and P0 governance (`arandu-protocol.md`).

## Core Philosophy (`arandu-protocol`)

1. **Dynamic Skill Selection & Orchestration Gate:** Never load all skills by default; load only the minimal subset required for the active task.
2. **Living Sources of Truth:** Follow `PRD.md` at the project root and record architectural decisions per batch in `docs/adr/`.
3. **Strict Scope Discipline:** Change only what was requested; report unrelated bugs discovered along the way before touching them.
4. **Reuse Over Invention:** Inspect existing codebase patterns and native framework capabilities before adding abstractions.
5. **Strict Stack & Convention Adherence:** Follow the chosen stack conventions, `PRD.md`, and accepted ADRs.

## Included Components

| Component | Count | Purpose |
| :--- | :--- | :--- |
| **Agents** | 20 | Domain specialist and orchestration roles (`.agents/agent/`) |
| **Skills** | 337 | License-audited open-source skills loaded on demand (`.agents/skills/`) |
| **Workflows** | 13 | Repeatable slash-command workflows (`.agents/workflows/`) |
| **Rules** | 7 | P0 `arandu-protocol.md`, routing, safety, design, and coding rules |
| **Memory** | 4 | Project conventions, tech decisions, preferences, and feedback |
| **Hook** | 1 | Native `PreToolUse` safety gate (`.agents/hooks/`) |

## Quick Start

```bash
npx arandu init
arandu update --dry-run
arandu update
arandu rollback
arandu status
```

Metadata lives in `.agents/.arandu/` and backups in `.arandu-backups/`.

## Verification

```bash
npm run generate:agents
npm run check:agents
npm run test:toolkit
npm run check:antigravity
npm run test:antigravity
npm run test:cli
```

## Attribution & License

- Derived from [vudovn/ag-kit](https://github.com/vudovn/ag-kit) (**MIT License**).
- Bundled open-source skills and required notices are tracked in [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
- Released under the [MIT License](./LICENSE).
