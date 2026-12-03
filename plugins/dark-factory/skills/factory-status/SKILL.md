---
name: factory-status
description: Use when asked what the factory is doing, what is waiting on a human, or for the state of the backlog. Read-only summary of docs/tasks by status. Changes nothing.
---

# Factory status

Read-only. Read `docs/tasks/Tasks.md` and each task file's frontmatter (the task
file is the source of truth for `status`; the brackets only mirror it).

Read `main`'s copy and nothing else: `main` is the state, and the protocol's
**Where the state lives** says nothing reads another branch's task file. A branch
carries the work, not the status.

Print two groups:

**Waiting on the factory** — `planning`, `planned`, `in_progress`,
`changes_requested`, and `approved` (to land).

**Waiting on a human** — `draft` (set `planning` or `planned`), `plan_review`
(read the plan, then `planned` or `planning`), `in_review` (review it, then
`approved` or `changes_requested`), and an `approved` task whose request is open
but not merged.

One line each: `<id> [<status>, <priority>] — <what happens next>`. Finished
(`done`, `cancelled`) tasks are counted, not listed. Do not edit any file.

A task whose task file has a `pr:` line appends ` — <url>`, so the read-only view
answers "where do I review this". Read the URL from the task file; never build
one from the remote.

An `in_review` or `approved` task with a `pr:` line also gets **one host query** —
`gh pr view <url> --json state`, or the `glab` equivalent, the tool chosen the way
the protocol's host reference chooses it — and what comes back appends to that
task's line:

| Status | Request | Line says |
| :- | :- | :- |
| `in_review` | merged | ` — merged, set approved` |
| `in_review` | closed, not merged | ` — closed without merging` |
| `approved` | merged | ` — merged, the next pass lands it` |
| `approved` | open | ` — open, not merged` |
| either | open at `in_review` | nothing: that is what the line already means |

The `approved` rows are why the query covers that status too: the **Waiting on a
human** group above already promises to name "an `approved` task whose request is
open but not merged", and until now nothing read the host, so that promise could
not be kept.

Still read-only — the query writes no file and sets no status. A host that cannot
be reached is **not an error**: `gh` missing, unauthenticated, rate-limited or
offline prints every line this skill printed before and says once that the
request states are unknown.
