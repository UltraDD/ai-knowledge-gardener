---
index_schema: knowledge-gardener/v1
updated: 2026-06-01
scope: minimal example workspace
kind: root
---

# Minimal Workspace Index

> Updated: 2026-06-01. Small artificial workspace for demonstrating AI Knowledge Gardener.

## Read First

Read this index when:
- Understanding the example workspace.
- Testing navigation, maintenance, and validation behavior.

Do not use this index for:
- Real user data -> use a private workspace entry instead.
- Source-code implementation work -> inspect source files directly.

## Overview

This example contains a docs folder and a decision log. It is intentionally small and safe for public demos.

## Authority Sources

| Topic | File / path | When to read in full |
|---|---|---|
| Product docs | `docs/INDEX.md` | When routing docs questions |
| Decisions | `decisions/INDEX.md` | When tracing why a choice was made |

## Directory Layout

| Slot | Path | Rule |
|---|---|---|
| Entry | `CONTEXT.md` | Root map |
| Docs | `docs/` | Current project documentation |
| Decisions | `decisions/` | Dated decision records |
| Archive | `archive/` | Historical material, skipped by default if added later |

## Task Routing

| User intent | First read | Then read if needed | Do not read first |
|---|---|---|---|
| Understand the product docs | `docs/INDEX.md` | `docs/product-overview.md` | `decisions/` |
| Trace navigation decisions | `decisions/INDEX.md` | `decisions/2026-06-01-index-first.md` | All docs recursively |

## Current Gaps

- No archive exists yet.

## Maintenance Rules

- Update this index when adding a new top-level durable folder.
- Keep examples artificial and publishable.
- Add child indexes only when a folder becomes a durable reading surface.
