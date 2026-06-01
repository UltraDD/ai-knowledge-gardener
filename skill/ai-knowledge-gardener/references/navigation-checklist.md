# Navigation Checklist

Use this checklist when answering a discovery, synthesis, architecture, or decision-tracing request in a Markdown-heavy workspace.

## Task-Time Checklist

1. **Restate the target** in one sentence.
2. **Identify the smallest likely entry point** based on the user's scope.
3. **Read that entry point** before reading body documents.
4. **Extract routing information**: candidate paths, authority sources, exclusions, and maintenance notes.
5. **Pick 1-3 body files** that are directly relevant to the user's question.
6. **Read those files in full**.
7. **Decide whether the answer has enough evidence**.
8. **If not, expand one level** through an index or linked authority source.
9. **Answer with a source note** naming what was actually read.
10. **Report missing indexes as gaps** instead of silently broadening the scan.

## Entry Priority

| Need | Start with |
|---|---|
| Whole workspace orientation | `CONTEXT.md`, root `README.md`, or root `INDEX.md` |
| Project docs | Project `README.md`, then `docs/INDEX.md` |
| Decisions | `decisions/INDEX.md` or `adr/INDEX.md` |
| Research notes | `research/INDEX.md` or nearest domain index |
| Personal knowledge area | Domain `INDEX.md` |
| One named file | The named file directly |

## Missing Index Fallback

When no index exists:

1. List only the current directory **one level deep**.
2. Choose the 1-3 most relevant files by name and local context.
3. Tell the user the index gap.
4. Avoid recursive scanning unless the user explicitly asks for a full audit.

Example:

```markdown
This folder has no `INDEX.md`, so I listed one level and read `README.md` plus `architecture.md`. Gap: add `docs/INDEX.md` if this folder will keep growing.
```

## Expansion Budget

| Step | Default budget |
|---|---|
| Entry indexes | 1-3 files |
| Full body documents | 1-3 files |
| Additional expansion | One index-routed level at a time |

Raise the budget only when:
- The user asks for a full audit.
- The index explicitly routes to more files.
- The answer would be misleading without additional evidence.

## Stop Signals

Stop and return to the protocol if:

- You are opening files because they are nearby, not because an index routed you there.
- You are recursively listing Markdown files before checking for a root map.
- You are reading archive files before current authority sources.
- You are citing a document family without naming actual files read.
- You are treating search hits as authority.
- You are expanding to another domain without a reason tied to the user's task.
