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

1. **Clean tree.** `git status --short` must show nothing but untracked files. A
   dirty tree → stop and report it.
2. Read `docs/tasks/Tasks.md` and each task file's frontmatter, on `main` and
   nowhere else. `main` is the state — the protocol's **Where the state lives**
   says so, and says that nothing reads another branch's task file. Do not go
   looking for one.
3. **`commit_state_changes` must be on.** It is the key that keeps the state on
   `main`, and off it leaves a status change uncommitted, which is a dirty tree,
   which step 1 refuses on the next pass. A pass therefore cannot work a backlog
   whose `Tasks.md` says `commit_state_changes: false`: stop and report it, as
   with a dirty tree.

Writing follows from the same rule: the code is committed on the task branch, and
the task file — its `status`, its `## AI review` and its `## How to review` — plus
the backlog brackets are committed on `main`. The protocol says how; this is only
the reminder that a branch holds no part of the state.

## What the factory may do

Only transitions the protocol gives to the agent:

| Status | Action |
| :- | :- |
| `planning` | write the plan, set `plan_review`, stop on that task |
| `planned` | implement, tests, docs, AI review, `## How to review`, set `in_review` |
| `changes_requested` | fix what the review asked, AI review, set `in_review` |
| `approved` | land it as `approved` → `done` says |
| `in_progress` | a task left half-done: continue it |

## What the factory never does

* `draft` → anything, `plan_review` → `planned` or `planning`, `in_review` →
  `approved`, any `cancelled`. Those are a human's. A `draft`, `plan_review`,
  `in_review` or `cancelled` task is skipped, not nudged.
* Implement a task sitting at `plan_review`. Reaching `planned` is what says a
  human read the plan, and the pass that wrote the plan is not the one that
  clears it.
* Merge a request on the host. With `create_pull_request` on, `approved` →
  `done` stops at "not merged yet".
* Set `approved` because the AI review found nothing. The AI review is a
  pre-filter, and the human gate is unchanged.
* Revert, reset or force-push.
* Pick up an entry no human has blessed: `draft`, or brackets that name no status
  at all. **A missing `file:` line is not that signal.** An entry whose status is
  one of the factory's with no task file yet is picked up like any other:
  `/task:task <name>` creates the task file from the entry and then runs the
  transition, which is the protocol's own second step. Judging by the `file:`
  line instead of the status is what made a pass do nothing on a backlog of
  `planning` entries.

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
   * Out of scope → leave the code alone and record the finding in the task file
     on `main`, so the human sees it at the gate. Do not add a backlog entry for
     it: entering new work is a human's.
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
   `plan_review`, `in_review`, `cancelled`) is not nudged: say which gate it
   waits at and stop.
   `max_tasks_per_run` is not consulted — a named run is one task.
2. **No argument?** Order candidates: `high` before `medium` before `low`, then
   backlog order, and take at most `max_tasks_per_run` (user config, default 3).
   An entry counts as a candidate when its status is one of the factory's,
   whether or not it has a task file yet.
3. For each candidate, run the transition from the table by following
   `/task:task <name>`.
4. **Stop the whole pass** at the first failing test, failed build or git error.
   Leave that task as it is, say what failed, and do not try the next task.
5. Each task's work is committed as the protocol says before the next one starts.

The pre-flight is the same either way: a named run still refuses a dirty tree.

## Where a request lives

The protocol opens the request, not the factory: with `create_pull_request` on it
reads `origin`, drives `gh` or `glab`, and writes the URL into the task file as a
`pr:` line. `pr_host_url` (user config, default empty) does not change that.
Empty means what happens today. A value names the host where requests are created
and tracked, for a repository whose `origin` is not that host — a mirror, a
self-hosted instance, a Bitbucket repository pushed to from elsewhere.

The factory uses it for two things, and never to open a request:

* **Tracking.** It is the host the factory names when it has to say where a
  review is waiting and the task file has no `pr:` line to quote.
* **Refusing by name.** `pr_host_url` naming a host the protocol cannot drive —
  anything that is neither a `gh` nor a `glab` host, Bitbucket today — is reported
  before the transition that would open a request: name the configured URL as the
  place a human must open it by hand, leave the task `in_progress`, and stop that
  task. Never invent a request, and never fall back to a local merge.

The factory also never passes its own host to `gh`. Creating a request from
somewhere other than `origin` is a rule the protocol does not have, and this
plugin adds none.

## Report

End with one line per task touched — `<id>: <from> → <to>` — then one line listing
tasks that are waiting on a human and the gate each waits at. Nothing moved →
say "nothing to do" and list those waiting tasks.

A task whose task file has a `pr:` line reports where the review is:
`<id>: <from> → <to> — <url>`. The URL is **read from the task file**, never
constructed from the remote or from `pr_host_url`, because the host wrote it and a
guessed URL is worse than none. No `pr:` line → the line is unchanged.

`create_pull_request` on, the transition reached `in_review`, and still no `pr:`
line: say so on that task's line. The protocol already stops when `gh` or `glab`
is missing or unauthenticated, and a pass that fell silent about it would read as
a success.

Every status in the report is `main`'s, which is the only copy read, so a human
reading `main` after a pass sees exactly what the pass acted on.

A named run reports the same line for the one task. A named task with no
transition for the factory to make says so: the gate it waits at, or that it is
already `done`.
