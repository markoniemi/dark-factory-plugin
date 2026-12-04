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

A task at `in_review` with a `pr:` line also asks the host for its checks, with
one read-only `gh pr checks <url>` per task, and appends the verdict: ` — checks
green`, ` — checks failing: <names>`, or ` — checks pending`. A host that cannot be
reached, or `gh` missing, appends nothing and prints the line as it would offline.
Asking the host never stops the view and never writes a file.

A task at `in_review` or `cancelled` with a `pr:` line also asks the host for the
request's state, with one `gh pr view <url> --json state,mergeable` per task. An
`in_review` task makes one more call, the `gh pr checks` above, so it makes two
read-only calls and a `cancelled` task makes one. The state and the checks verdict
share the `in_review` line:

| Request | Line says |
| :- | :- |
| `MERGED` | ` — merged on the host` |
| `CLOSED` | ` — closed without merging` |
| `OPEN`, `mergeable` `CONFLICTING` | ` — conflicting with main` |
| `OPEN`, `mergeable` `MERGEABLE` | nothing: an open, clean request is what the line already means |
| `OPEN`, `mergeable` `UNKNOWN` | ` — mergeability not computed yet` |

The merged line stops at what the host says. It does not name the protocol's next
step, because that rule belongs to the protocol and changed between versions.

A `cancelled` task is counted, not listed, unless its `pr:` line names a request that
is still `OPEN`. That task is listed as `<id> [cancelled] — open request, no longer
valid: <url>`, so a human can close it. The factory never closes it.

A host that cannot be reached, or `gh` missing or unauthenticated, prints the line
as it would offline, with one note that the request states are unknown. It never stops
the view.
