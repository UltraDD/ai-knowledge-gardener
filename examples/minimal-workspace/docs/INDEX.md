---
index_schema: knowledge-gardener/v1
updated: 2026-06-01
scope: minimal example docs
kind: docs
---

# Example Docs Index

> Updated: 2026-06-01. Routes the artificial product docs in the minimal workspace.

## Read First

Read this index when:
- Answering product-doc questions in the example workspace.
- Demonstrating index-first navigation.

Do not use this index for:
- Decision history -> read `../decisions/INDEX.md` instead.

## Overview

The docs folder contains current explanatory material for the example product.

## Authority Sources

| Topic | File / path | When to read in full |
|---|---|---|
| Product overview | `product-overview.md` | When explaining the example product |

## Directory Layout

| Slot | Path | Rule |
|---|---|---|
| Entry | `INDEX.md` | This routing file |
| Authority | `product-overview.md` | Current product explanation |

## Task Routing

| User intent | First read | Then read if needed | Do not read first |
|---|---|---|---|
| Explain the example product | `INDEX.md` | `product-overview.md` | `../decisions/` |

## Current Gaps

- No runbook docs yet.

## Maintenance Rules

- Update this index when durable docs are added, moved, or archived.
- Keep summaries short and route to source files.
