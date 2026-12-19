# codebase-map

[English](README.md) | [简体中文](README.zh-CN.md)

A lightweight, cross-agent [Agent Skill](https://agentskills.io) for maintaining living repository architecture documentation (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `docs/subsystems/`, and `LESSONS.md`).

Keep verified architectural contracts, source pointers, and repository-specific pitfalls in one clean structure so any coding agent can navigate your codebase accurately without scattered specs or repeated mistakes.

---

## Key Features

- **Cross-tool entrypoints upfront**: Bootstraps `AGENTS.md` as the single source of truth alongside thin `CLAUDE.md` and `GEMINI.md` pointers (`@AGENTS.md`, `@LESSONS.md`)—no duplicated prose, compatible with Antigravity, Claude Code, Gemini CLI, Codex, Cursor, and more.
- **Progressive disclosure**: Keeps `AGENTS.md` lean (target ≤ 120 lines), maps source directories via `Key Paths` in `docs/subsystems/README.md`, and loads only the relevant `<subsystem>.md` on demand.
- **Code > Docs ground truth**: Requires verifying linked source files before planning or editing, fixing doc drift in the same PR, and keeping unimplemented proposals out of living subsystem docs.
- **Self-cleaning `LESSONS.md`**: Filters out one-off noise, deduplicates overlapping entries, enforces a size budget (~30 entries / ~150 lines), and promotes or prunes rules once enforced by lint, types, tests, or subsystem docs.
- **Target-language adaptive**: Skill instructions stay in English for broad portability, while generated repository docs automatically match your project's existing documentation language (or your current conversation language).
- **Zero dependencies**: Pure Markdown skill with structured workflows and checklists—no external runtime or custom scripts required.

---

## Generated Repository Layout

When bootstrapped in a target project, `codebase-map` creates and maintains:

```text
<your-repo>/
├── AGENTS.md                  # Canonical entry point, repo commands, global rules, pointers
├── CLAUDE.md                  # Thin tool pointer (@AGENTS.md, @LESSONS.md)
├── GEMINI.md                  # Thin tool pointer (@AGENTS.md, @LESSONS.md)
├── LESSONS.md                 # Distilled repository pitfalls and enforceable rules
└── docs/
    └── subsystems/
        ├── README.md          # Subsystem index (scope, key paths, sync rules)
        └── <subsystem>.md     # Current responsibilities, contracts, source links, checks
```

---

## Supported Workflows

| Mode | When it triggers | What the agent does |
| --- | --- | --- |
| **Bootstrap / Migrate** | Setting up AI docs for the first time or consolidating legacy docs | Inspects repo manifests & existing docs, proposes a 3–8 subsystem draft for approval, creates all entrypoints and verified docs, and self-checks links. |
| **Code Change** | Planning or editing code in a documented repository | Reads `LESSONS.md` and owning `<subsystem>.md`, verifies linked source files first, and syncs affected docs in the same PR. |
| **Capture Lesson** | Correcting a mistake, edge case, or unwritten repo rule | Deduplicates against `LESSONS.md` and records a concise `Scope` / `What went wrong` / `Rule` entry. |
| **Audit / PR Check** | Checking doc sync before opening a PR | Maps `git diff --name-only` to `Key Paths`, checks contracts, links, symbols, orphan docs, and file size budgets. |
| **Prune / Restructure** | Trimming bloated docs or splitting/retiring subsystems | Promotes invariants to subsystem docs, removes test/lint-enforced or obsolete lessons, and updates indexes/links. |

> **Out of scope by design**: `codebase-map` will not trigger for user-facing `README.md` files, external API docs, changelogs, contract-preserving internal refactors, or cross-project personal preferences.

---

## Usage Examples

Once installed, your coding agent automatically detects `codebase-map` when relevant—or you can invoke it explicitly (e.g., `/codebase-map` in supported clients):

- **Bootstrap a repo**: *"Initialize codebase-map docs for this repository. Propose the subsystem breakdown first."*
- **Migrate existing docs**: *"Consolidate our existing AGENTS.md, CLAUDE.md, and docs/ into the codebase-map structure."*
- **Capture a lesson**: *"Remember this pitfall in LESSONS.md: never mutate the shared cache object directly without cloning."*
- **Pre-PR sync audit**: *"Check our current git diff against docs/subsystems/ and make sure all contracts and links are in sync."*
- **Prune overgrown docs**: *"Audit and prune LESSONS.md—promote stable invariants into subsystem docs and remove obsolete entries."*

---

## Skill Contents

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | Skill metadata, negative triggers, mode router, and core rules |
| [`references/templates.md`](references/templates.md) | Standard templates for `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `docs/subsystems/`, and `LESSONS.md` |
| [`references/maintenance-guide.md`](references/maintenance-guide.md) | Repo discovery, subsystem slicing heuristics, migration guide, `LESSONS.md` pruning matrix, and manual PR audit checklist |

---

## Conventions Enforced

- **Single source of truth**: Every fact lives in one canonical file and is linked elsewhere; `CLAUDE.md` and `GEMINI.md` remain thin pointers.
- **Stable references**: Repo-relative forward-slash paths (`src/auth/session.ts`) paired with stable symbol names (`createSession`)—never local absolute paths, Windows backslashes, volatile line numbers, or large code dumps.
- **Verified behavior only**: Living subsystem docs describe implemented, verified behavior; designs and proposals stay in plans or PRs.
