# Bootstrap Workflow

Use this workflow when the user asks to create an index system for a Markdown workspace, repository, docs folder, Obsidian vault, decision log, research folder, or personal knowledge base.

The goal is **not** to index every folder. The goal is to create the **smallest useful map** that lets future agents start in the right place.

## Success Criteria

A bootstrap pass is successful when it creates or updates:

- One root entry map, usually `CONTEXT.md`
- `INDEX.md` files for the most important long-term folders
- Clear routing for common tasks
- Explicit skip rules for low-value folders
- Schema-compliant index frontmatter for new or substantially rewritten indexes
- A final report of created files, skipped folders, and remaining gaps

## Bootstrap Threshold

Bootstrap only when the workspace is genuinely Markdown-heavy or documentation-routing-heavy.

**Good triggers:**

- No root map exists and there are several durable Markdown areas
- Docs, decisions, notes, reports, or research folders have grown beyond ad hoc reading
- Current authority and historical material are mixed together
- The user explicitly asks to make the workspace AI-readable

**Weak triggers:**

- A code repository has many source files but only a small README
- A user asks for one bug fix, one source explanation, or one exact file
- The workspace feels messy but there is no durable documentation surface

For weak triggers, do not bootstrap by default. Use native project entry points or ask for a narrower docs target.

## Step 1: Define Scope

Confirm the filesystem scope from the user's request or current workspace. Do not expand above that scope.

| User request | Scope |
|---|---|
| "Bootstrap this repo" | Repository root |
| "Index my docs folder" | Docs folder only |
| "Make this Obsidian vault AI-readable" | Vault root |

If scope is ambiguous, pick the current working directory and say so.

## Step 2: Inventory One Level

List the root directory one level deep. Identify likely long-term surfaces by name and contents.

**Prefer:**

- `apps/`, `projects/`, `packages/`
- `docs/`, `knowledge/`, `notes/`
- `decisions/`, `adr/`, `architecture/`
- `research/`, `reports/`, `reviews/`
- Domain folders with several Markdown files

**Skip by default:**

- `.git/`, dependency folders, build outputs, caches, coverage, temporary folders
- Binary asset folders unless they contain durable documentation
- Archives unless the user asks for historical tracing

## Step 3: Read Existing Entries

Before writing, read existing root entry candidates if present:

- `CONTEXT.md`
- `README.md`
- `INDEX.md`
- `AGENTS.md`

For candidate domain folders, read existing `README.md` or `INDEX.md` first. If none exists, inspect only one level of filenames and at most 1-3 representative Markdown files.

## Step 4: Choose Index Targets

Create indexes for folders that meet at least one condition:

- They are a major workspace domain or project group.
- They contain several durable Markdown files.
- They mix authority, notes, reports, and archive material.
- Future agents would not know which file is current.
- The user explicitly named the folder as important.

Do not create indexes for empty, generated, dependency-related, or rarely-read folders.

## Step 5: Write Root Map

Create or update the root map. Prefer `CONTEXT.md` for a workspace-level AI navigation map. Use root `README.md` when the repository already treats README as the public entry and the user wants that.

Root map should include:

- What the workspace contains
- Major domains and their entry files
- Authority sources
- Task routing
- Default skip rules
- Current gaps
- Maintenance rules

## Step 6: Write Domain Indexes

For each chosen target folder, create `INDEX.md` unless `README.md` is already the established entry.

Each domain index should include:

- When to read it
- What is out of scope
- Authority sources
- Directory layout
- Task routing
- Current gaps
- Maintenance rules

Keep indexes short. Link to detailed documents instead of summarizing everything.

## Step 7: Validate

After creating or substantially rewriting indexes, run the validator if scripts are available:

```bash
python scripts/validate_indexes.py <workspace-root>
```

Fix broken local paths and required-section errors. If the workspace intentionally keeps legacy indexes, report that validation is partial instead of forcing a bulk migration.

## Final Report

```markdown
Created indexes:
- `CONTEXT.md`
- `docs/INDEX.md`
- `decisions/INDEX.md`

Skipped:
- `node_modules/` -- generated dependency folder
- `dist/` -- build output
- `archive/` -- historical material, not needed for current routing

Remaining gaps:
- `research/` has enough files to deserve an index, but names are ambiguous; review later.
```

## Safety Rules

- Do not overwrite a substantial existing README or INDEX without preserving its content.
- Do not move user files during bootstrap unless explicitly asked.
- Do not add frontmatter to every Markdown file.
- Do not build search databases, embeddings, or generated catalogs.
- Do not create empty folders to make a layout look complete.
- Do not index credentials, local environment files, or private exports.
