# Templates

Use these templates when bootstrapping a repository or adding a new subsystem reference.

**Language rule**: Adapt headings, prose, and placeholders to match the target repository's existing documentation language. If the repository has no docs yet, match the current conversation language. Keep file paths, symbol names, and shell commands verbatim.

---

## `AGENTS.md`

Canonical entry point and single source of truth for all coding agents. Keep concise (target ≤ 120 lines); push deep subsystem details into `docs/subsystems/`.

```markdown
# Agent Instructions

## Overview
- <One-sentence summary of what this repository does and its core tech stack.>

## Repository layout
- `<dir>/` — <Responsibility>
- `<dir>/` — <Responsibility>

## Common commands
- Build: `<command>`
- Test: `<command>`
- Lint / Typecheck: `<command>`

## Subsystem design and review
Before changing a documented subsystem, check the [subsystem index](docs/subsystems/README.md), read the owning `<subsystem>.md`, and verify the linked source files. Update the owning reference in the same PR whenever contracts or runtime behavior change.

## Lessons
Before changing code, read [LESSONS.md](LESSONS.md) for active repository pitfalls and rules.

## Hard boundaries
- <Optional: generated directories, vendor code, or protected files that must not be edited by hand. Remove this section if unused.>
```

---

## `CLAUDE.md`

Thin tool entrypoint created upfront during bootstrap alongside `AGENTS.md`. Never duplicate prose here—keep all instructions in `AGENTS.md`.

```markdown
@AGENTS.md
@LESSONS.md
```

---

## `GEMINI.md`

Thin tool entrypoint created upfront during bootstrap alongside `AGENTS.md`. Never duplicate prose here—keep all instructions in `AGENTS.md`.

```markdown
@AGENTS.md
@LESSONS.md
```

---

## `docs/subsystems/README.md`

```markdown
# Subsystem Design References

These documents describe verified current responsibilities, runtime paths, state invariants, and boundaries. Match changed paths against the index below, read the owning reference, and verify linked source files before planning or editing.

| Subsystem | Scope | Key Paths | Reference |
| --- | --- | --- | --- |
| Example | Core responsibility in one phrase | `src/example/` | [example.md](example.md) |

## Maintenance rules
- Update the owning reference in the same PR when a change alters a documented responsibility, interface, schema, config key, state transition, runtime path, upstream/downstream contract, compatibility rule, or failure behavior.
- Skip prose edits for internal refactors that preserve all documented contracts and referenced symbols.
- Keep each fact in one canonical document and link to it from other docs.
- Reference repo-relative forward-slash paths and stable symbol names (for example, `src/auth/session.ts` (`createSession`)). Avoid line numbers and pasted implementation dumps.
```

---

## `docs/subsystems/<subsystem>.md`

```markdown
# <Subsystem Name>

## Responsibilities & boundaries
- **Owns**: <What this subsystem is responsible for.>
- **Out of scope / delegated**: <What explicitly belongs to other subsystems.>

## Source of truth
- `<path/to/file.ext>` (`SymbolName`, `AnotherSymbol`) — <Role>
- `<path/to/config.ext>` — <Key config or schema>

## Main runtime paths
- <Entry point> -> <Key step> -> <Output or side effect>

## Upstream & downstream
- **Callers / consumers**: <Subsystems or entry points that depend on this subsystem.>
- **Dependencies**: <Subsystems, stores, or external APIs this subsystem calls and key contracts.>

## State transitions & constraints
- <Valid states, invariants, compatibility rules, and failure/fallback behavior.>

## Verification
- **Automated**: `<exact test / typecheck / lint command>`
- **Manual** (if applicable): <Specific scenario to verify when automated coverage is insufficient.>
```

---

## `LESSONS.md`

```markdown
# Lessons

Durable repository-specific rules distilled from past mistakes and user corrections. Read before changing code.

Keep this file lean (~30 entries / ~150 lines max). Merge duplicate rules; delete entries once enforced by linting, types, or tests, or promote permanent subsystem invariants into `docs/subsystems/<subsystem>.md`.

## YYYY-MM-DD — <Short title>
- **Scope**: `<global | subsystem:<name> | path/prefix>`
- **What went wrong**: <1-2 sentences describing the mistake or failed assumption.>
- **Rule**: <Concrete check or constraint to apply before editing.>
```
