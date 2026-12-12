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

0. **`main_branch`.** Read the `main_branch` key from the frontmatter of
   `docs/tasks/Tasks.md`, default `main`. Validate it with
   `git check-ref-format --branch <value>`, and check that it exists locally. A bad
   value stops the pass and is reported. Everywhere below, `main` means this branch:
   the state, the merge target and the base of a request.
1. **Clean tree.** `git status --short` must show nothing but untracked files. A
   dirty tree → stop and report it.
1a. **Sync `<main_branch>` with `origin`.** First run `git branch --show-current`. If it
   does not print `<main_branch>`, stop and report `pass started on <branch>, not
   <main_branch>`: `git merge` acts on the checked-out branch, and a task branch must
   not be the one moved. Then run `git fetch origin`, and count with
   `git rev-list --left-right --count <main_branch>...origin/<main_branch>`. Then:
   * behind only → `git merge --ff-only origin/<main_branch>` on `<main_branch>`. If that fails, stop and report.
   * ahead only → continue, and report how many commits are not pushed.
   * diverged (ahead and behind both above zero) → `git merge --no-edit origin/<main_branch>`
     on `<main_branch>`. This is the normal state after a request merges: local `main` has
     status commits, and the host has its squash.
     * Clean merge → continue, and report the merge.
     * Conflicts, every one under `docs/tasks/` → keep local's side of each file:
       `git checkout --ours -- <file>` and `git add <file>`, or `git rm <file>` when
       local deleted it. Then `git commit --no-edit`, continue, and name the files in
       the report. Local `main` is the state, so its side is the one kept.
     * Any conflict outside `docs/tasks/` → `git merge --abort`, **stop the pass**,
       and name the conflicting files. A named run stops too.
   * up to date → continue, and report `main: in sync`.

   The fast-forward and the merge are the only writes this step makes. A merge keeps
   every commit on both sides, so the status history survives it. Never rebase, reset
   or push here: pushing `main` is the human's. After a merge local `main` is ahead
   only, so the next pass continues and reports the unpushed count.
   If the fetch fails because the host cannot be reached, continue on local `main`,
   and report `main: host not checked`, so a human reading the log knows the state
   may be stale.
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
| `in_review` with a merged request | follow `/task:task` for the next transition from here |
| `in_review` with an open request | answer new comments: reply on the host and record under `## Comments`; the status stays `in_review` |

The protocol says whether there is one. If it gives none, the task stays where it is
and the report says so. This skill does not say what a merge means.

## What the factory never does

* `draft` → anything, `plan_review` → `planned` or `planning`, `in_review` →
  `approved` or `changes_requested`, any `cancelled`. Those are a human's. A
  `draft` or `plan_review` task is skipped, not nudged, and a `cancelled` one gets
  only the protocol's cleanup. An `in_review` task is skipped too, with two
  exceptions: a merged request goes wherever the protocol sends it, and an open
  request gets its new comments answered. Replying and recording are not transitions,
  so they are the factory's; approving, requesting changes and merging are not.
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

**Bring the branch up to date first.** This runs only on a route into `in_review`
from `in_progress` or `changes_requested`, never on a task already at `in_review`,
which the factory does not act on. `origin/<main_branch>` is current here, because the
pass's step 1a fetch has run before any task is touched. If the base has moved since
the branch was cut (`git merge-base --is-ancestor origin/<main_branch> <branch>` fails),
run `git merge origin/<main_branch>` on the branch, before any reviewer runs, so the
review and the request see the code that will land. A remote squash the branch lacks
counts as "main moved". Without a branch there is nothing to merge.

* Clean merge → commit it on the branch, and record `base: main moved, merged <sha>`
  in `## AI review`.
* Conflicts → resolve them. A `"version"` line in `plugin.json` resolves to the
  higher of the two versions. Any other conflict is resolved by the factory from the
  task's plan and both sides, and the reviewers below review that resolution. Record
  `base: conflicts resolved in <files>`.
* A merge that cannot be committed at all → `git merge --abort`, stop the task, and
  name the files. This is a git error, so it stops the pass as one always does.

1. **Pick the reviewers.** `review_skill` (user config, default `auto`) names
   them. It is a comma-separated list: each entry is a skill or slash command,
   invoked verbatim, and they run one after another on the same diff. `auto`
   resolves to one reviewer, the first of these that exists:
   1. a `code-review` skill — the built-in `/code-review`, or a project's own;
   2. a project's own `review` or `test` skill;
   3. `ponytail:ponytail-review`;
   4. none installed → review the diff yourself: read the task file's plan and
      description, read `git diff <main_branch>...<branch>` (the task's commits on `<main_branch>`
      when there is no branch), and list findings.

   `off` skips the phase. A reviewer that is missing or errors is skipped with a
   note; the others still run, and it does not stop the pass. Only when no
   reviewer resolves at all does the factory fall back to option 4 of the list
   above, reviewing the diff itself. Name every
   reviewer that ran in the report.
2. **Triage** every finding, from all reviewers together, against the task file's
   plan and description. Nothing identifies a finding stably, so two reviewers
   naming one issue are not merged: the fix is one commit, and the `## AI review`
   line says both named it.
   * In scope → fix it, and commit on the task branch (`main` with
     `create_branch` off).
   * Out of scope → leave the code alone and record the finding in the task file
     on `main`, so the human sees it at the gate. Do not add a backlog entry for
     it: entering new work is a human's.
3. **Repeat** at most `review_rounds` times (user config, default 2), so the fixes
   are reviewed too. In-scope findings still open when the rounds run out do **not**
   stop the pass: set `in_review` with them recorded and let the human decide at the
   gate. An unfixed finding is a review result, not a build failure — a failing test
   or build met while fixing is a failure, and stops the pass as always. The rounds
   apply to the whole reviewer list, not to each reviewer.
4. **Record it** in the task file as a `## AI review` section above
   `## How to review`: one line per round naming the reviewers, how many findings,
   what was fixed and in which commit, and what was left out of scope. Zero
   findings is also a line, so the section exists whenever the phase ran.

## The check loop

The host's checks run on the pushed request, and they start at the push, so they
are still pending when the status would be set. This step is inside the same
transition as the AI review, and it runs only when `create_pull_request` is on and
the transition has pushed and opened the request. Order on that route: commit,
AI review and its fixes, push, open the request, write `pr:`, **then this loop**,
then set `in_review` only when every check is green, or when the budget is spent with
the failure recorded. A pass that ends without a verdict leaves the task at `in_progress`.

1. **Wait for the checks.** Read the `pr:` line and run `gh pr checks <url>` — the
   URL the host wrote, never one built here. Poll about once a minute until no check
   is pending. A check is *pending* while the output lists it without a conclusion.
2. **Read the verdict.** Every check green → the loop ends. A failing check is a
   finding: triage it as step 2 of the AI review, fix what is in scope, commit,
   push, and go back to 1.
3. **Own budget.** At most **2** remote fix rounds **in total per task, across
   passes**, counted apart from `review_rounds`, so a red build cannot starve the local
   reviewer of its rounds. The count is read from the task file's `## Check loop`
   section before the loop starts, and one line is appended there after each round:
   `pass <date>: round <n>, <checks failing or green>`. Only the factory writes that
   section; the protocol never reads it.
4. **Timeout.** If checks are still pending after **20 minutes**, stop waiting. Leave
   the task at `in_progress` with "checks never settled" recorded in the task file, no
   round spent, and name it on the task's report line. The next pass retries it.
5. **Host unreadable.** If `gh pr checks` cannot run — missing, unauthenticated, or
   the host unreachable — leave the task at `in_progress` with "checks unreadable"
   recorded, no round spent. Say so in the report. This never stops the pass: an
   unreachable host is not a failing test, and the next pass retries it.

The loop runs until every check is green or the budget is spent. A red check with the
budget spent goes to `in_review` with `checks failing: <names>` recorded: the one red
path the protocol's gate allows. A pass that ends without a verdict (a check that never
settles, an unreadable host) leaves the task at `in_progress` with the reason recorded,
and the next pass resumes it at this loop, not at the implementation. A local test or
build that fails while the factory works stops the pass.

## The pass

1. **Named a task?** Then it is the only candidate. Match the argument the way the
   protocol's `/task:task` matches it: against the `Tasks.md` headings whole and
   with the kind prefix stripped, and against the task file names,
   case-insensitively, an unambiguous partial match being enough. No match, or
   two → stop and say which, because guessing which task to run unattended is
   worse than doing nothing. A named task the factory does not own (`draft`,
   `plan_review`, `in_review`, `cancelled`) is not nudged: say which gate it
   waits at and stop. A named run touches that one task and does no housekeeping.
2. **No argument?** A pass does two kinds of work, in this order:
   * **Housekeeping, with no limit:** every `approved` task, every `in_review` task
     whose request is merged, and every `cancelled` task that still has a local
     branch to delete, in backlog order. This is git and `gh` work only.
   * **Comment answers, with no limit:** every `in_review` task with an open request.
     The factory reads its comments and reviews, replies on the host, and records each
     comment under `## Comments` on `main` as `acted: <what was said>` or
     `declined: <reason>`. It skips any comment already recorded, so a second pass with
     no new comments replies to nothing. It never changes code here: a comment that
     asks for a change gets a reply saying so, and is recorded as
     `declined: change requested; a human sets changes_requested`. The task stays
     `in_review`, and the reply is not a transition.
   * **At most one model task:** one task at `planning`, `planned`,
     `changes_requested` or `in_progress`. Writing a plan counts as that one task.
     A task at `in_progress` goes first, because it is work already started.
     Otherwise take `high` before `medium` before `low`, then backlog order.

   An entry counts as a candidate when its status is one of the factory's,
   whether or not it has a task file yet.
3. For each candidate, run the transition from the table by following
   `/task:task <name>`. A `cancelled` task gets only the protocol's cleanup, and its
   status never changes.
4. **Stop the whole pass** at the first failing local test, failed local build or
   git error. Leave that task as it is, say what failed, and do not try the next
   task. A failing **remote** check is not one of these: it is a finding handled in
   the check loop and does not stop the pass.
5. Each task's work is committed as the protocol says before the next one starts.

The pre-flight is the same either way: a named run still refuses a dirty tree.

## Where a request lives

The protocol opens the request, not the factory: with `create_pull_request` on it
reads `origin`, drives `gh` or `glab`, and writes the URL into the task file as a
`pr:` line. The factory quotes that line and builds no URL of its own. Opening a
request from somewhere other than `origin` is a rule the protocol does not have,
and this plugin adds none.

## Report

End with one line per task touched — `<id>: <from> → <to>` — then one line listing
tasks that are waiting on a human and the gate each waits at. Nothing moved →
say "nothing to do" and list those waiting tasks.

A task whose task file has a `pr:` line reports where the review is:
`<id>: <from> → <to> — <url>`. The URL is **read from the task file**, never
constructed from the remote, because the host wrote it and a guessed URL is worse
than none. No `pr:` line → the line is unchanged.

A task at `in_review` whose `pr:` line exists also carries the check verdict from
the check loop: ` — checks green`, or ` — checks failing: <names>, budget spent`. A
task still at `in_progress` after a red or unreadable pass reports ` — waiting:
checks failing, <n> rounds left`, ` — waiting: checks never settled`, or ` — waiting:
checks unreadable`.

A task at `in_review` with an open request also reports its comments: ` — comments: <n> new, <m> answered`,
with `<n>` the new comments this pass and `<m>` how many were recorded in total, or
` — comments: none new` when the pass found nothing to answer.

A task at `in_review` or `cancelled` with a `pr:` line also carries the request's
state, from one `gh pr view <url> --json state,mergeable`. An `in_review` task makes
two read-only calls in all, this one and the checks above, and a `cancelled` task
makes one. The state is one of: ` — merged on the host`, ` — closed without merging`, ` — conflicting with main`, or
` — mergeability not computed yet`. An open request that merges cleanly adds nothing.
The state line uses the same table as `/dark-factory:factory-status`, and the merged
line stops at what the host says, because the protocol owns the step after it.

A `cancelled` task whose `pr:` line names a request still `OPEN` gets its own line:
`<id> [cancelled] — open request, no longer valid: <url>`. The factory never closes
it. Each query is one per task, and a host that cannot be reached prints the line as
it would offline, with one note that the request states are unknown. It never stops
the pass.

`create_pull_request` on, the transition reached `in_review`, and still no `pr:`
line: say so on that task's line. The protocol already stops when `gh` or `glab`
is missing or unauthenticated, and a pass that fell silent about it would read as
a success.

The sync outcome is one line before the task lines: `main: in sync`, `main:
fast-forwarded to origin (<n> commits)`, `main: <n> commits not pushed`, `main:
merged origin (<n> commits)`, `main: merged origin, kept local in <files>`, `main:
diverged — conflicts in <files>, stopped`, or `main: host not checked`.

Every status in the report is `main`'s, which is the only copy read, so a human
reading `main` after a pass sees exactly what the pass acted on.

A named run reports the same line for the one task. A named task with no
transition for the factory to make says so: the gate it waits at, or that it is
already `done`.
