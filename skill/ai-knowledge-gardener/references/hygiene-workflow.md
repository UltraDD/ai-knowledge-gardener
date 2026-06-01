# Hygiene Workflow

Use this workflow for task closeout, workspace cleanup, artifact routing, and periodic knowledge-health review.

The agent is an **editor**, not a recorder. A recorder appends everything. An editor decides what deserves to survive, where it belongs, and what should be deleted or archived.

## Closeout Mode

Run Closeout when a task produced durable knowledge or left files behind.

### Checklist

1. Identify touched surfaces: docs, decisions, indexes, reports, exports, screenshots, generated assets, scripts, or examples.
2. Classify each artifact by lifecycle: authority, decision, analysis, review, raw, temporary, archive, or delete.
3. Update the nearest index when the artifact is durable and should be discoverable later.
4. Remove or move temporary clutter before final report.
5. Report what was kept, archived, deleted, skipped, and left as a gap.

## Artifact Classification

| Question | If yes | Usual action |
|---|---|---|
| Will future agents read this before acting? | Authority | Keep near the surface entry and route from index |
| Does it explain why a choice was made? | Decision | Put under `decisions/` or `adr/`; route from decision index |
| Is it a one-time investigation? | Analysis | Put under `analysis/` or `reports/`; do not mark as authority |
| Is it a recurring retrospective? | Review | Put under `reviews/`, `weekly/`, or equivalent |
| Is it original input data? | Raw | Keep append-only; document source and privacy |
| Is it an intermediate generated file? | Temporary | Delete or place in ignored `_work/` with expiry |
| Is it superseded but historically useful? | Archive | Put under `archive/`; skip by default |

## Drift Review

Use Health Review when the user asks to clean up, make a workspace easier for agents, or check whether docs are stale.

Inspect a **bounded area**, not the entire disk.

Look for:

- Indexes pointing to missing files
- Body documents that became authority but are not routed
- Reports or dated notes sitting beside authority files
- Archive paths listed as default reads
- Stale "current" language in old files
- Repeated agent behavior that lists files manually because no route exists
- Root-level clutter created by generated artifacts

## Review Cadence

| Review | Scope | Output |
|---|---|---|
| Task closeout | Current task files | Kept/archived/deleted/gaps |
| Light health review | One folder or project | Stale routes and quick fixes |
| Deep health review | A workspace area with indexes | Drift map, proposed repairs, validation |

Do not turn a light review into a whole-workspace audit unless the user asks.

## Editing Rules

- Prefer updating an existing entry over creating a parallel one.
- Prefer small route repairs over broad rewrites.
- Prefer archiving or deleting stale material over keeping duplicate "current" docs.
- Use absolute dates in durable documents.
- Do not rewrite raw data, logs, exports, or original evidence in place.
- Do not leave ordinary generated artifacts at workspace root.
- Do not ask the user to classify artifacts when the local context is enough; make the judgment and explain it.

## Closeout Report Template

```markdown
Kept:
- `docs/INDEX.md` -- routed the new deployment runbook
- `docs/runbooks/deploy.md` -- current runbook

Archived:
- `docs/old-deploy-notes.md` -> `archive/old-deploy-notes.md`

Deleted:
- `_work/draft-output.md` -- temporary generated draft

Gaps:
- `docs/decisions/` has no `INDEX.md`; add one if more ADRs appear.

Validation:
- `python scripts/validate_indexes.py .` passed.
```

## Dangerous Patterns

- Appending every useful thought into one giant file.
- Creating a new "final" document while leaving older finals unmarked.
- Updating body docs but not the route that tells agents to read them.
- Letting temporary screenshots, reports, or generated pages remain at root.
- Treating archive files as active source of truth.
- Building a vector database before fixing the human-readable map.
