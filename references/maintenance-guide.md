# Bootstrap, Migration & Maintenance Guide

Read this guide when bootstrapping an existing repository, migrating legacy agent docs, restructuring subsystems, or pruning `LESSONS.md` and `AGENTS.md`.

---

## 1. Bootstrapping an Existing Repository

### Step 1: Discover before writing
Inspect the repository to ground every documented claim in verified files:
- Build, test, and lint manifests (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI workflows).
- Top-level directory layout and primary entry points.
- Existing agent or architecture docs (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/`, `docs/`).
- Active documentation language (follow existing repo docs; fall back to the current conversation language if none exist).

### Step 2: Slice subsystems sensibly
- Aim for **3–8 cohesive subsystems** for an initial map (fewer for small repos).
- Partition by **domain ownership or runtime boundary** (for example, `auth`, `checkout`, `sync-engine`, `storage`), not one doc per file and not one monolithic catch-all doc.
- Group thin shared helpers into a single `shared` or `core` subsystem rather than creating tiny scattered docs.
- Document project-specific contracts, data flows, and non-obvious invariants—skip generic framework behavior agents already know.
- Present a concise draft table (`Subsystem | Proposed Scope | Key Paths`) to the user and confirm boundaries before generating individual `<subsystem>.md` files.

### Step 3: Migrate existing docs safely
When `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or `docs/` already exist:
- **Never overwrite blindly.** Read existing files first and preserve every valid constraint.
- Consolidate durable repository rules, commands, and pointers into `AGENTS.md` (target ≤ 120 lines).
- Move deep architectural descriptions into `docs/subsystems/<subsystem>.md`.
- Move historical pitfall notes into `LESSONS.md` using the unified entry format.
- Once all unique content from `CLAUDE.md` or `GEMINI.md` has been merged into `AGENTS.md` or `LESSONS.md`, convert `CLAUDE.md` and `GEMINI.md` into thin pointer files (`@AGENTS.md`, `@LESSONS.md`).
- If only some entrypoint files exist, create the missing ones upfront so `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` are all in place.

---

## 2. Evolving Subsystems

### Adding a subsystem
1. Create `docs/subsystems/<subsystem>.md` from `references/templates.md`.
2. Add its row (`Subsystem`, `Scope`, `Key Paths`, `Reference`) to `docs/subsystems/README.md`.
3. Update `Upstream & downstream` in any neighboring subsystem docs that interact with it.

### Splitting or renaming a subsystem
- Consider splitting when a subsystem doc exceeds ~200 lines or covers two independently changing domains.
- Update `docs/subsystems/README.md` and every inbound link across `AGENTS.md`, `docs/subsystems/*.md`, and `LESSONS.md`.

### Retiring a subsystem
- Delete the obsolete `<subsystem>.md`, remove its row from `docs/subsystems/README.md`, and remove stale references from `AGENTS.md` and `LESSONS.md`.

---

## 3. Pruning & Promoting `LESSONS.md`

Run a pruning pass when `LESSONS.md` exceeds ~30 entries or ~150 lines, or during periodic repo cleanup.

| Condition | Action |
| --- | --- |
| Now enforced by lint, typecheck, schema validation, or automated tests | **Delete** — automated checks replace prose reminders. |
| Permanent architectural invariant of one specific subsystem | **Promote** into `docs/subsystems/<subsystem>.md` under `State transitions & constraints`, then delete from `LESSONS.md`. |
| Two or more entries share the same root cause | **Merge** into one sharper, general rule. |
| Referenced module, API, or workflow no longer exists | **Delete** as obsolete. |
| Cross-project personal style preference rather than a repo rule | **Remove** from repo (belongs in personal global rules). |

---

## 4. Manual PR Sync & Health Audit Checklist

Run this checklist before opening a PR or when auditing an existing documentation map:

1. **Map diff to subsystems**: Inspect `git diff --name-only` (against the base branch or working tree) and match changed paths against `Key Paths` in `docs/subsystems/README.md`.
2. **Trace impact beyond edited lines**: Check upstream callers, downstream consumers, shared schemas, and configs for every touched subsystem.
3. **Verify contract accuracy**: Confirm every modified responsibility, interface, state transition, failure mode, and command in `docs/subsystems/` matches the final code.
4. **Check links and symbols**: Confirm all Markdown links, repo-relative file paths, and named symbols across `AGENTS.md`, `docs/subsystems/*.md`, and `LESSONS.md` still exist and resolve cleanly (no broken links, no Windows backslashes, no hardcoded line numbers).
5. **Check index completeness**: Confirm every `docs/subsystems/*.md` file (except `README.md`) has a row in `docs/subsystems/README.md`, and every row points to an existing file.
6. **Check size budgets**: Flag `AGENTS.md` (> 120 lines) or `LESSONS.md` (> 150 lines) for consolidation/pruning.
7. **Confirm verification ran**: Ensure every test, lint, or check command cited as passing actually ran after the final edit.
