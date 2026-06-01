# Use Index-First Navigation

> Date: 2026-06-01

## Context

Agents waste context when they read every Markdown file before understanding the workspace shape.

## Decision

Use `CONTEXT.md` and local `INDEX.md` files as first-read routing surfaces.

## Consequences

Agents can answer common questions by reading one index and one or two source files. Missing indexes are reported as gaps instead of becoming an excuse for recursive scanning.
