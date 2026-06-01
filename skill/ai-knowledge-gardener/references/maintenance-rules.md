# Maintenance Rules

Use these rules when an indexed Markdown workspace changes over time.

Maintain mode is deliberately smaller than Bootstrap. Its job is to repair the closest affected route, not to redesign the whole workspace.

## Growth Gate

Before creating a durable new directory, document series, or project surface, create an entry contract first:

- `README.md` for projects, tools, and repositories
- `INDEX.md` for knowledge domains, docs folders, decision logs, and recurring document series
- `CONTEXT.md` for a workspace-level map

The entry contract should describe scope, authority sources, directory layout, task routing, known gaps, and maintenance rules before durable body files accumulate.

## When to Add a Child Index

Add a child `INDEX.md` or `README.md` when any of these are true:

- A subfolder has more than a handful of durable Markdown files.
- A folder contains both current authority and historical/archive material.
- A folder starts receiving recurring reports, reviews, or decision records.
- Agents have twice needed to list files manually to understand the same area.
- New contributors would not know which file is current.

## Maintain Mode Triggers

Enter Maintain mode only when an existing index system is present and at least one trigger is concrete.

Update the nearest index when:

- Adding a durable document
- Moving or renaming a durable document
- Deleting a durable document that was indexed
- Archiving a document that was previously current
- Adding a new recurring document series
- Adding a new project, domain, or decision log
- Changing which file is authoritative
- Discovering a missing or stale route while answering a task
- Validation reports a missing required section, invalid schema field, or broken local path

Do not enter Maintain mode merely because the user says "the workspace is a little messy." Ask for the target area or treat it as a Bootstrap planning discussion if no index system exists.

## Staleness Tests

| Check | Stale signal | Repair |
|---|---|---|
| Local paths | A path named in Authority Sources, Task Routing, or Markdown links no longer exists | Update, remove, or mark archived path |
| Durable additions | New durable Markdown files are not reachable from the nearest relevant index | Add route or gap note |
| Authority | The current source of truth changed but the index still points to the old file | Update authority row and out-of-scope routes |
| Growth | A child folder now has more than a handful of durable docs or mixed current/archive material | Add or propose a child index |
| Schema | `CONTEXT.md` or `INDEX.md` misses required frontmatter or required sections | Adopt `knowledge-gardener/v1` schema or document legacy status |
| Recency | Visible or frontmatter `updated` date is older than a known doc move, archive, or authority change | Refresh date after real content change |

Do not rely on timestamps alone. A newer body file does not always mean the index is stale; it matters only when the new file changes routing, authority, gaps, or maintenance rules.

## Maintain Workflow

1. Confirm scope from the user's named folder or current working directory.
2. Find the nearest entry: `CONTEXT.md`, local `INDEX.md`, or established `README.md`.
3. Identify the concrete delta from the user's stated change, Git status/diff, or one-level inventory.
4. Read only affected sources.
5. Patch authority tables, task-routing rows, out-of-scope redirects, current gaps, and maintenance rules.
6. Validate schema and local links when applicable.
7. Report updated indexes, checked paths, skipped areas, and remaining gaps.

## Keep Indexes Useful

**Prefer:**

- Short scope statements
- Explicit authority paths
- Task-routing tables
- Current known gaps
- Links to detailed documents

**Avoid:**

- Copying long excerpts from body documents
- Listing every minor file
- Mixing current authority with superseded history
- Creating empty directories to look complete
- Letting archive material appear as a default reading path

## Maintain Report Template

```markdown
Updated indexes:
- `docs/INDEX.md` -- added route for `architecture/payment-flow.md`

Checked:
- `docs/architecture/payment-flow.md`
- `docs/INDEX.md`

Skipped:
- `archive/` -- historical material, not part of this route

Remaining gaps:
- `docs/runbooks/` has enough durable docs to deserve a child index later.

Validation:
- `python scripts/validate_indexes.py .` passed.
```
