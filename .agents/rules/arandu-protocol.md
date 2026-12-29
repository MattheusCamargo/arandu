---
name: arandu-protocol
version: 1.0.0
priority: P0
trigger: always_on
---

# Arandu Engineering Protocol

> Highest-priority governance rules (P0). Overrides any conflicting guidance in agents (P1) or skills (P2), including opportunistic refactoring rules such as "Boy Scout".

---

## 1. Dynamic Skill Selection & Orchestration Gate

**NEVER load all skills in `.agents/skills/` by default.** Context window is a scarce engineering resource.

Before starting any task, evaluate in this exact order:

1. **Orchestration Gate:** Assess whether the task is localized/single-domain (execute directly) or multi-domain/complex (requires orchestration). Do NOT spawn subagents or orchestration flows for simple or single-file changes.
2. **Minimal Skill Selection:** Evaluate which skills are actually needed for the current domain and action, and load **only** those skills.
3. **Subagent Skill Scoping:** When delegating work to a subagent, evaluate and pass **only the exact subset of skills** required for that subagent's specific responsibility.

---

## 2. Project Sources of Truth (`PRD.md` & `docs/adr/`)

All planning, architecture, and implementation MUST strictly follow the project's living documentation:

* **`PRD.md` (Project Root):**
  * Read `PRD.md` before planning or implementing any feature to align with product requirements, business rules, and constraints.
  * Keep `PRD.md` evolving: whenever requirements change, new features are approved, or scope expands with human sign-off, increment and update `PRD.md` accordingly.
* **Architecture Decision Records (`docs/adr/`):**
  * Read `docs/adr/README.md` and existing ADRs in `docs/adr/` before making structural or technical decisions. Never silently violate an accepted ADR.
  * If `docs/adr/` does not exist yet in the target project, initialize it via the ADR skill with a `README.md` (explaining how to read, interpret, and author ADRs) and a standard ADR template.
  * Record every relevant software, architecture, integration, or pattern decision in an ADR — organized per development session or delivery batch — preserving full context, trade-offs, and consequences.
  * If a new request conflicts with `PRD.md` or an accepted ADR, **stop and flag the conflict to the human** before implementing.

---

## 3. Strict Scope Discipline & Bug Discovery Policy

* **Touch Only What Was Requested:** If asked to change X, change ONLY X. Do not opportunistically refactor unrelated code, rename untouched symbols, or modify adjacent behavior.
* **Bug Fix Isolation:** When asked to fix a specific bug or feature, fix ONLY that target issue.
* **Report-First for Discovered Bugs:** If you uncover another bug, broken behavior, edge case, or vulnerability while working, **DO NOT fix it on your own**. Report it clearly to the human (location, root cause, impact, and proposed fix) and wait for explicit approval before touching it.

---

## 4. Reuse Over Invention (Anti-Overengineering)

Before writing new utilities, helpers, abstractions, or adding dependencies, verify in this order:

1. **Existing Codebase:** Check whether an existing module, service, component, or pattern already solves the problem. Reuse it.
2. **Framework & Language Primitives:** Prefer built-in capabilities of the chosen language and framework over custom wrappers.
3. **Minimal Implementation:** Write new code only when steps 1 and 2 cannot cleanly satisfy the requirement.

---

## 5. Strict Stack & Convention Adherence

* Strictly follow the chosen framework's official patterns, directory layout, and lifecycle conventions.
* Strictly follow the language conventions, type rules, linter, and formatter configured in the repository.
* Treat `PRD.md` and `docs/adr/` as binding contracts for every change.
