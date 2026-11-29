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
answers "where do I review this". Read the URL from the task file; never build one
from the remote or from `pr_host_url`.
