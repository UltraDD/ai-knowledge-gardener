---
name: ai-knowledge-gardener
description: Navigate, bootstrap, maintain, validate, and clean up Markdown-heavy workspaces. Use when the user asks to organize docs, create an Obsidian vault, build a decision log, set up a research folder, or make an AI project workspace readable for agents; asks where to start reading without recursively scanning every Markdown file; asks to create, repair, or validate CONTEXT.md / INDEX.md maps; asks to clean up stale docs, route new artifacts, perform task closeout, or decide what knowledge should be kept, archived, indexed, or deleted. Do not use as the primary source-code navigation tool for ordinary implementation work, small bug fixes, single-file edits, or repositories whose useful entry points are package manifests, tests, source routes, and type definitions rather than durable Markdown documentation.
---

# AI Knowledge Gardener

AI Knowledge Gardener keeps Markdown workspaces readable for humans and AI agents. It combines index-first navigation with closeout hygiene: first read the map, then do the work, then repair the map and remove clutter.

The core promise: make knowledge bases sustainable without turning every task into a recursive scan, a vector database project, or a pile of stale summaries.

## Mode Selector

Choose exactly one primary mode, then use secondary checks only when needed.

| Mode | Use when | Primary action | Read |
|---|---|---|---|
| Navigate | The user asks a question, asks where to start, or wants a decision/doc traced | Read indexes, then 1-3 relevant source files | `references/navigation-checklist.md` |
| Bootstrap | The user asks to organize, index, or make a Markdown workspace AI-readable | Create a root map and the smallest useful set of domain indexes | `references/bootstrap-workflow.md`, `references/index-template.md` |
| Maintain | Existing indexes are stale after files moved, grew, changed authority, or gained new durable docs | Update the nearest affected index only | `references/maintenance-rules.md` |
| Closeout | A task produced durable docs, reports, screenshots, notes, decisions, or knowledge worth keeping | Classify artifacts, update routes, archive/delete clutter, report what was kept | `references/hygiene-workflow.md` |
| Health Review | The user asks for cleanup, drift review, workspace hygiene, or "make this easier for a new agent" | Review index health, authority drift, stale routes, and clutter hotspots | `references/hygiene-workflow.md`, then `references/maintenance-rules.md` |
| Validate | The user asks whether indexes are valid, or after Bootstrap/Maintain | Run the validator and fix schema/link issues when authorized | `scripts/validate_indexes.py` |

For a tiny task, do the smallest useful version. Do not bootstrap or health-review a whole workspace when the user only named one file.

## First Gate: File Changes

If the user explicitly asks to use this skill and the task may create, update, move, archive, or delete files, present a concise change plan before editing unless the user has already clearly asked you to proceed.

The plan should state:

- chosen mode
- filesystem scope
- likely files or directories to inspect
- likely files to create or update
- validation command or manual check

Read-only Navigate tasks do not need this extra confirmation.

## Core Workflow

1. Define the smallest relevant scope.
2. Find the nearest entry file: `CONTEXT.md`, `INDEX.md`, or an established `README.md`.
3. Read indexes before body documents.
4. Follow authority sources and task-routing rows.
5. Read only 1-3 directly relevant body files unless the index or user request justifies more.
6. Do the requested work.
7. If files changed or durable artifacts were created, perform Closeout.
8. Validate index files when schema-compliant indexes are created or substantially updated.
9. Report what was read, changed, skipped, and left as a gap.

## Navigation Rules

Prefer the smallest entry that can route the task.

| Scope | Preferred entry |
|---|---|
| Whole workspace | `CONTEXT.md`, root `README.md`, or root `INDEX.md` |
| Project or app | Project `README.md`, then `docs/INDEX.md` if present |
| Domain knowledge | Domain `INDEX.md` |
| Decisions | `decisions/INDEX.md`, `adr/INDEX.md`, or equivalent decision log |
| Procedural docs | Relevant `SKILL.md`, runbook, or process index |

If no index exists, list only the current directory one level deep, choose the most relevant 1-3 files, and report the missing-index gap instead of silently widening into a recursive scan.

## Closeout Rules

Use Closeout after a task creates or changes durable knowledge.

Classify each artifact before keeping it:

| Artifact type | Usual destination | Rule |
|---|---|---|
| Entry map | `CONTEXT.md`, `INDEX.md`, or `README.md` | Must explain scope, authority, routing, and maintenance |
| Current source of truth | Authority source named by an index | Keep few; update routes when authority changes |
| Decision record | `decisions/` or `adr/` | Explain why, alternatives, and date |
| One-time analysis | `analysis/` or `reports/` | Do not let it masquerade as current authority |
| Recurring review | `reviews/`, `weekly/`, or similar | Add route when a series becomes durable |
| Raw export or log | `raw/`, `exports/`, or ignored output folder | Keep append-only; do not clean in place |
| Temporary work | `_work/`, `tmp/`, or delete before final report | Do not leave root-level clutter |
| Archive | `archive/` | Historical, skipped by default unless tracing history |

When in doubt, keep the durable route small and name the gap. Do not invent a large directory hierarchy for neatness.

## Index Quality Bar

A healthy index lets a future agent answer these questions after reading one file:

- What does this area cover?
- What is outside this area?
- Which files are current authority?
- Which files are historical or low priority?
- Where should common tasks begin?
- What gaps should not trigger a full recursive scan?

Create new indexes with the `knowledge-gardener/v1` schema from `references/index-template.md`.

## Validation

Run the bundled validator from the skill folder:

```bash
python scripts/validate_indexes.py <workspace-root>
```

The validator checks `CONTEXT.md` and `INDEX.md` files for required frontmatter, required sections, and broken local links. Treat failures as actionable index issues. If fixing them requires file edits and the user has not authorized changes, present a plan first.

## Report Format

For discovery or synthesis:

```markdown
Read indexes: `CONTEXT.md`, `docs/INDEX.md`
Read full files: `docs/architecture.md`
Not expanded: `archive/`, unrelated app docs
Gaps: `docs/decisions/` has no `INDEX.md`
```

For change work:

```markdown
Updated:
- `docs/INDEX.md` -- added route for `docs/runbooks/deploy.md`

Checked:
- `docs/runbooks/deploy.md`
- `docs/INDEX.md`

Skipped:
- `archive/` -- historical material

Validation:
- `python scripts/validate_indexes.py .` passed
```

For tiny tasks, use a sentence instead of a block.

## Guardrails

- Do not recursively read all Markdown files as the first move.
- Do not treat a file listing as an index unless no index exists.
- Do not build embeddings, a vector store, a database, or a custom search tool for the first pass.
- Do not create empty folders to make a layout look complete.
- Do not let archive material become the default reading path.
- Do not copy long summaries from body documents into indexes.
- Do not cite "the docs" vaguely; name the indexes and full files actually read.
- Do not route private exports, credentials, or local environment files into public indexes.

## Reference Routing

| Need | Read |
|---|---|
| Answer a documentation discovery, synthesis, or tracing request | `references/navigation-checklist.md` |
| Bootstrap a new index system | `references/bootstrap-workflow.md` and `references/index-template.md` |
| Create or review an index | `references/index-template.md` |
| Repair stale indexes after docs move or grow | `references/maintenance-rules.md` |
| Close out a task, route artifacts, prune clutter, or review drift | `references/hygiene-workflow.md` |
| Validate index schema and local links | Run `scripts/validate_indexes.py` |

## Boundaries

For code-heavy repositories, this skill is a documentation navigation and hygiene layer. Use normal code navigation for implementation details: package manifests, tests, source entry files, route definitions, public APIs, and type definitions.

For privacy-sensitive workspaces, never publish the index contents blindly. Indexes can reveal private project names, decision history, or file paths. Create a public-safe copy if the output will leave the user's machine.
