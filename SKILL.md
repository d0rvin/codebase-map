---
name: codebase-map
description: >-
  Maintains living repository architecture documentation for coding agents
  (AGENTS.md, CLAUDE.md, GEMINI.md, docs/subsystems/, LESSONS.md). Use when
  bootstrapping or migrating project AI docs, changing a documented subsystem,
  capturing a user correction or recurring pitfall as a lesson, auditing doc
  sync before a PR, or pruning overgrown docs. Don't use for user-facing
  READMEs, external API docs, changelogs, internal refactors that preserve all
  documented contracts, or cross-project personal preferences (store those in
  personal global rules instead).
---

# Codebase Map

Keep architectural contracts, source pointers, and hard-won repository rules in a single, living structure so any coding agent can work accurately without scattered specs or repeated mistakes.

**Documentation language**: Write and update generated repository docs (`AGENTS.md`, `docs/subsystems/*.md`, `LESSONS.md`) in the language of the target project's existing documentation; if none exists yet, default to the current conversation language. Keep file paths, symbol names, and shell commands verbatim.

## Mode Router

Choose the workflow matching the current task:

| Task | Action | Load on demand |
| --- | --- | --- |
| **Bootstrap / Migrate** | First-time setup or consolidating existing agent docs | [`references/templates.md`](references/templates.md), [`references/maintenance-guide.md`](references/maintenance-guide.md) |
| **Code Change** | Plan and edit code in a documented repo, then sync docs in the same change | Owning `docs/subsystems/<subsystem>.md`, `LESSONS.md` |
| **Capture Lesson** | Record a user correction, missed edge case, or unwritten repo rule | `LESSONS.md` |
| **Audit / PR Check** | Verify doc sync, links, symbols, and size budgets before finishing | [`references/maintenance-guide.md`](references/maintenance-guide.md) (Section 4) |
| **Prune / Restructure** | Trim overgrown `LESSONS.md` / `AGENTS.md`, or split/retire subsystems | [`references/maintenance-guide.md`](references/maintenance-guide.md) (Sections 2–3) |

## Repository Layout

```text
/
├── AGENTS.md                  # Canonical entry point, repo commands, global rules, pointers
├── CLAUDE.md                  # Thin tool pointer (@AGENTS.md, @LESSONS.md)
├── GEMINI.md                  # Thin tool pointer (@AGENTS.md, @LESSONS.md)
├── LESSONS.md                 # Distilled repository pitfalls and enforceable rules
└── docs/
    └── subsystems/
        ├── README.md          # Subsystem index (scope, key paths, sync rules)
        └── <subsystem>.md     # Current responsibilities, contracts, source links, checks
```

`AGENTS.md` is the single source of truth. Create `CLAUDE.md` and `GEMINI.md` upfront alongside `AGENTS.md` during bootstrap so teammates using any coding agent land on the same map; never duplicate prose into pointer files.

## Bootstrap or Migrate a Repo

When the documentation map is missing or incomplete and the user wants to set it up, read [`references/templates.md`](references/templates.md) and [`references/maintenance-guide.md`](references/maintenance-guide.md), then:

1. **Discover & merge**: Inspect build/test manifests, directory layout, and any existing `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or `docs/`. Preserve valid existing rules by merging rather than blindly overwriting.
2. **Confirm subsystem boundaries**: Propose a concise subsystem draft (`Subsystem | Proposed Scope | Key Paths`, typically 3–8 cohesive subsystems for existing repos) and get user confirmation before generating individual `<subsystem>.md` files.
3. **Create the full entrypoint set**: Create `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `LESSONS.md`, `docs/subsystems/README.md`, and confirmed `<subsystem>.md` files grounded strictly in verified source files.
4. **Self-check**: Confirm every generated link, relative path, and symbol name resolves.

## Before Changing Code

1. Read `LESSONS.md` (if present) so known repository traps and rules are active in context.
2. Match affected paths against `Key Paths` in `docs/subsystems/README.md`, read every owning `<subsystem>.md`, and inspect the linked source files before planning or editing.
3. **Code > Docs**: Source code is the source of truth for current behavior. If a doc has drifted from existing code, plan against verified code behavior, clarify with the user if the discrepancy might be a bug, and fix the stale doc in the same change.
4. Keep proposals separate from living docs: discuss unimplemented designs in plans or PR descriptions, and write only verified implemented behavior into `docs/subsystems/`.

## Sync Docs in the Same Change

- **Update** the owning `docs/subsystems/<subsystem>.md` in the same PR/commit when a change alters:
  - documented responsibilities, boundaries, or upstream/downstream contracts;
  - public interfaces, data schemas, config keys, or environment variables;
  - state transitions, invariants, main runtime paths, compatibility rules, or failure/fallback behavior;
  - referenced file paths or exported symbol names.
- **Skip** prose edits for internal refactors, private helper additions, local variable renames, or formatting changes that preserve all documented contracts and references.
- When adding, splitting, renaming, or retiring a subsystem, update `docs/subsystems/README.md` (and affected links in `AGENTS.md` or neighboring subsystem docs) in the same change.
- **Reference conventions**:
  - Keep each fact in one canonical doc and link to it elsewhere.
  - Use repo-relative forward-slash paths (`src/auth/session.ts`) and stable symbol names (`createSession`).
  - Never use local absolute paths, Windows backslashes (`\`), volatile line numbers (`#L42`), or large pasted blocks of implementation code.

## Capture Lessons on Correction

Whenever the user corrects a mistake, points out a missed edge case, or states an unwritten repository rule:

1. **Filter**: Record only durable, reusable repository-specific rules. Skip one-off typos, transient tool hiccups, and cross-project personal preferences.
2. **Deduplicate**: Check existing entries in `LESSONS.md` first. Merge into an existing rule if the root cause overlaps; otherwise append a concise entry:
   - **Scope**: `<global | subsystem:<name> | path/prefix>`
   - **What went wrong**: what failed or what assumption was wrong.
   - **Rule**: the concrete check or constraint that prevents recurrence.
3. **Prune & promote**: Keep `LESSONS.md` lean (~30 entries / ~150 lines max). When an entry is enforced by linting, types, or tests—or becomes a permanent subsystem invariant—prune or promote it per [`references/maintenance-guide.md`](references/maintenance-guide.md).

## Review & Audit Before Finishing

1. Inspect `git diff --name-only` and trace affected callers and consumers beyond the edited lines to identify every impacted subsystem via `docs/subsystems/README.md`.
2. Confirm updated contracts match the final implementation and that all Markdown links, repo-relative paths, and symbol names across `AGENTS.md`, `docs/subsystems/`, and `LESSONS.md` resolve.
3. Confirm `docs/subsystems/README.md` matches the actual files in `docs/subsystems/` with no orphan entries, and flag `AGENTS.md` (> 120 lines) or `LESSONS.md` (> 150 lines) for pruning.
4. Verify cited test, lint, and check commands actually ran after the final edit.
