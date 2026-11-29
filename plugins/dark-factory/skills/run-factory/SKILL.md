---
name: run-factory
description: Use when asked to run the factory, work the backlog unattended, or from /loop, cron or a scheduled agent. One pass over docs/tasks that advances every task whose next transition belongs to the agent, and stops at each human gate.
---

# Run factory

ARGUMENTS: with no argument, a pass works the backlog. With one, the argument
names the **only** task the pass may touch — the way to push a single task along,
or to test a change without waiting for a whole pass.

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
| `planned` | implement, tests, docs, AI review, `## How to review`, set `in_review` |
| `changes_requested` | fix what the review asked, AI review, set `in_review` |
| `approved` | land it as `approved` → `done` says |
| `in_progress` | a task left half-done: continue it |

## What the factory never does

* `draft` → anything, `in_review` → `approved`, any `cancelled`. Those are a
  human's. A `draft`, `in_review` or `cancelled` task is skipped, not nudged.
* Merge a request on the host. With `create_pull_request` on, `approved` →
  `done` stops at "not merged yet".
* Set `approved` because the AI review found nothing. The AI review is a
  pre-filter, and the human gate is unchanged.
* Revert, reset or force-push.
* Pick up a backlog entry that has no `file:` line — that is `next-task`, and no
  human has given it a status beyond `draft`.

## The AI review

The factory reads its own work before a human does. This is a **step inside** the
transition that reaches `in_review`, not a status and not a transition: the
protocol owns those, and `in_review` → `approved` stays a human's. Run it on
every route into `in_review`, from `in_progress` and from `changes_requested`,
after the code, tests and documentation are committed and before the status is
set.

Skip it when `review_skill` is `off`, and when the task committed no code — a
decision record has no diff to review.

1. **Pick the reviewer.** `review_skill` (user config, default `auto`) names it.
   Any value but `auto` and `off` is a skill or slash command, invoked verbatim.
   `auto` takes the first of these that exists:
   1. a `code-review` skill — the built-in `/code-review`, or a project's own;
   2. a project's own `review` or `test` skill;
   3. `ponytail:ponytail-review`;
   4. none installed → review the diff yourself: read the task file's plan and
      description, read `git diff main...<branch>` (the task's commits on `main`
      when there is no branch), and list findings.

   A reviewer that is missing or errors falls back to 1.4; it does not stop the
   pass. Name the reviewer that ran in the report.
2. **Triage** every finding against the task file's plan and description.
   * In scope → fix it, and commit on the task branch (`main` with
     `create_branch` off).
   * Out of scope → leave the code alone and record the finding in the task file,
     so the human sees it at the gate. Do not add a backlog entry for it: entering
     new work is a human's.
3. **Repeat** at most `review_rounds` times (user config, default 2), so the fixes
   are reviewed too. In-scope findings still open when the rounds run out do **not**
   stop the pass: set `in_review` with them recorded and let the human decide at the
   gate. An unfixed finding is a review result, not a build failure — a failing test
   or build met while fixing is a failure, and stops the pass as always.
4. **Record it** in the task file as a `## AI review` section above
   `## How to review`: one line per round naming the reviewer, how many findings,
   what was fixed and in which commit, and what was left out of scope. Zero
   findings is also a line, so the section exists whenever the phase ran.

## The pass

1. **Named a task?** Then it is the only candidate. Match the argument the way the
   protocol's `/task:task` matches it: against the `Tasks.md` headings whole and
   with the kind prefix stripped, and against the task file names,
   case-insensitively, an unambiguous partial match being enough. No match, or
   two → stop and say which, because guessing which task to run unattended is
   worse than doing nothing. A named task the factory does not own (`draft`,
   `in_review`, `cancelled`) is not nudged: say which gate it waits at and stop.
   `max_tasks_per_run` is not consulted — a named run is one task.
2. **No argument?** Order candidates: `high` before `medium` before `low`, then
   backlog order, and take at most `max_tasks_per_run` (user config, default 3).
3. For each candidate, run the transition from the table by following
   `/task:task <name>`.
4. **Stop the whole pass** at the first failing test, failed build or git error.
   Leave that task as it is, say what failed, and do not try the next task.
5. Each task's work is committed as the protocol says before the next one starts.

The pre-flight is the same either way: a named run still proves its sandbox and
still refuses a dirty tree.

## Report

End with one line per task touched — `<id>: <from> → <to>` — then one line listing
tasks that are waiting on a human and the gate each waits at. Nothing moved →
say "nothing to do" and list those waiting tasks.

A named run reports the same line for the one task. A named task with no
transition for the factory to make says so: the gate it waits at, or that it is
already `done`.
