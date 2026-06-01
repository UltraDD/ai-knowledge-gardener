---
index_schema: knowledge-gardener/v1
updated: 2026-06-01
scope: minimal example decisions
kind: decisions
---

# Example Decisions Index

> Updated: 2026-06-01. Routes dated decision records in the minimal workspace.

## Read First

Read this index when:
- Tracing why the example workspace uses index-first navigation.

Do not use this index for:
- Current product explanation -> read `../docs/INDEX.md` instead.

## Overview

The decisions folder records why durable workspace conventions were chosen.

## Authority Sources

| Topic | File / path | When to read in full |
|---|---|---|
| Index-first decision | `2026-06-01-index-first.md` | When explaining why the workspace avoids recursive scans |

## Directory Layout

| Slot | Path | Rule |
|---|---|---|
| Entry | `INDEX.md` | This routing file |
| Decisions | Dated Markdown files | One decision per file |

## Task Routing

| User intent | First read | Then read if needed | Do not read first |
|---|---|---|---|
| Explain the index-first decision | `INDEX.md` | `2026-06-01-index-first.md` | `../docs/` |

## Current Gaps

- No archived decisions yet.

## Maintenance Rules

- Add new decisions with `YYYY-MM-DD-topic.md` filenames.
- Update this index when adding, renaming, or archiving decision records.
