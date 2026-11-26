---
name: run-factory
description: Use when asked to run the factory, work the backlog unattended, or from /loop, cron or a scheduled agent. One pass over docs/tasks that advances every task whose next transition belongs to the agent, and stops at each human gate.
---

# Run factory

One pass of the dark factory. It drives the `task` plugin; it adds no rules of its
own to the protocol. Read the protocol first: `/task:task` (the `task:task` skill)
holds the statuses, the task file shape and the transitions. When this skill and
the protocol disagree, the protocol wins.

## Before anything

1. **Sandbox check.** Unattended work does not run on a human's own machine.
   Unless `require_sandbox` is `false` (plugin user config), prove you are inside
   a container sandbox. Any one of these is proof:

   ```sh
   env | grep -Eq '^(SBX|SANDBOX)'            # sbx sets its own variables
   test -f /.dockerenv                        # container filesystem marker
   grep -Eq 'docker|containerd' /proc/1/cgroup
   ```

   **Fail closed.** No proof, or the checks cannot run at all because the shell is
   a Windows or macOS host shell, → name the check that failed and stop. Do not
   reason past it: a human who wants a host run sets `require_sandbox` to `false`
   on purpose.

   Which variable sbx sets depends on its version, so when the first check is the
   only one that could apply and it finds nothing, report that instead of
   assuming either answer.
2. **Clean tree.** `git status --short` must show nothing but untracked files. A
   dirty tree → stop and report it.
3. Read `docs/tasks/Tasks.md` and each task file's frontmatter.

## What the factory may do

Only transitions the protocol gives to the agent:

| Status | Action |
| :- | :- |
| `planning` | write the plan, set `planned`, stop on that task |
| `planned` | implement, tests, docs, `## How to review`, set `in_review` |
| `changes_requested` | fix what the review asked, set `in_review` |
| `approved` | land it as `approved` → `done` says |
| `in_progress` | a task left half-done: continue it |

## What the factory never does

* `draft` → anything, `in_review` → `approved`, any `cancelled`. Those are a
  human's. A `draft`, `in_review` or `cancelled` task is skipped, not nudged.
* Merge a request on the host. With `create_pull_request` on, `approved` →
  `done` stops at "not merged yet".
* Revert, reset or force-push.
* Pick up a backlog entry that has no `file:` line — that is `next-task`, and no
  human has given it a status beyond `draft`.

## The pass

1. Order candidates: `high` before `medium` before `low`, then backlog order.
2. Take at most `max_tasks_per_run` (user config, default 3). For each, run the
   transition from the table by following `/task:task <name>`.
3. **Stop the whole pass** at the first failing test, failed build or git error.
   Leave that task as it is, say what failed, and do not try the next task.
4. Each task's work is committed as the protocol says before the next one starts.

## Report

End with one line per task touched — `<id>: <from> → <to>` — then one line listing
tasks that are waiting on a human and the gate each waits at. Nothing moved →
say "nothing to do" and list those waiting tasks.
