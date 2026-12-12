# The dark factory

A **dark factory** runs without the lights on: a backlog goes in, reviewed work
comes out, and nobody types prompts in between. This plugin is the driver. It
owns no rules of its own — the [`task`](https://github.com/markoniemi/task-plugin)
protocol is the state machine, and `dark-factory` repeats the part of it that
belongs to the agent.

| Piece | Job |
| :- | :- |
| `task` | Backlog entry → task file → plan → implementation → review → merge |
| `dark-factory` | One pass advances every transition the protocol gives to the agent, and stops at each human gate |
| A container sandbox | The boundary: the agent runs isolated, not on your machine |

Because `task` already reserves the gates that matter for a human, the factory
needs no permission model of its own.

## What is whose

| Transition | Who |
| :- | :- |
| `draft` → `planning` / `planned` | Human: deciding a task is worth doing |
| `planning` → `plan_review` | Factory: writes the plan |
| `plan_review` → `planned` / `planning` | Human: reads the plan |
| `planned` → `in_progress` → `in_review` | Factory: code, tests, docs, the AI review, `## How to review` |
| `in_review` → `approved` / `changes_requested` | Human: reads the diff, and merges the request when there is one |
| `in_review` with a merged request | Protocol: the agent takes the transition the protocol gives, when it gives one |
| `changes_requested` → `in_review` | Factory: fixes what the review asked |
| `approved` → `done` | Factory: merges the branch, or waits for the host to merge the request |
| any → `cancelled` | Human |

So a human's whole job is one column of a backlog file: give a `draft` a status,
accept a plan at `plan_review`, and read what comes back at `in_review`. Each of
the three is one word in the brackets.

The two gates that clear the factory's own work are deliberately not the
factory's: a plan it wrote is cleared at `plan_review`, and code it wrote is
cleared at `in_review`. Nothing it sets is also a clearance to go on.

## Install

```
/plugin marketplace add markoniemi/task-plugin
/plugin marketplace add markoniemi/dark-factory-plugin
/plugin install task@task-plugin
/plugin install dark-factory@dark-factory-plugin
```

`/task:init` then creates `docs/tasks/` in a project that has no backlog yet.

## Configure

The protocol's own configuration lives in the frontmatter of the project's
`docs/tasks/Tasks.md`:

```yaml
---
create_branch: true
create_pull_request: true
squash_on_merge: true
commit_state_changes: true
---
```

`create_pull_request: true` is the recommended setting for unattended work: every
change arrives as a reviewable request, and the factory never merges its own.
With it off, the factory commits on the task branch and a human reads the branch
instead.

`commit_state_changes: true` is **required**, not recommended, and it is the
protocol's default. Off, a status change is left uncommitted for a later commit
to carry — and an uncommitted change is a dirty tree, which the next pass refuses
at its own pre-flight. A pass that meets `commit_state_changes: false` stops and
says so.

Two settings belong to this plugin (`/plugin` → configure, or
`claude plugin configure dark-factory`):

| Option | Default | Means |
| :- | :- | :- |
| `review_skill` | `auto` | Which reviewer reads the factory's own work before `in_review`. `off` skips the phase; any other value is a skill or slash command invoked verbatim |
| `review_rounds` | 2 | The most review-and-fix cycles one task may run |

### Where a request lives

The protocol opens the request, not the factory: with `create_pull_request` on it
reads `origin`, drives `gh` for a GitHub remote or `glab` for a GitLab one, and
writes the URL into the task file as a `pr:` line. Both skills then quote that
line — the pass report and `factory-status` each append ` — <url>` — so a cron log
or a `/loop` transcript says where the review is waiting instead of making a human
open the task file.

The URL is always the one the host wrote. Neither skill builds a URL from the
remote, because a guessed URL is worse than none.

**Which host can be driven is the protocol's business.** Its host reference knows
`gh` and `glab` and nothing else, so a repository whose `origin` is Bitbucket
stops inside the protocol when `create_pull_request` is on; teaching it a third
host is a change to `task`, not to this plugin.

A `pr_host_url` option lived here in 0.4.0, meant to name the host for a
repository whose `origin` is not the review host. It was removed in 0.5.0 because
nothing read it: the protocol derives the host from `origin` and never consults
the factory, so the option's one behaviour — refusing a host that cannot be
driven — could never run. A host override is useful, but it belongs upstream in
`task`, which is the thing that opens requests. See
`### Which plugin owns a setting`.

Authentication is out of scope. A token has to reach `gh` or `glab` inside the
container; how it gets there is the caller's business, and this plugin says
nothing about it.

### Which plugin owns a setting

**A setting belongs to the plugin whose text acts on it.** Two tests, and they
have yet to disagree:

1. **Who acts on the value?** A key nothing reads is not configuration, it is a
   record of an intention.
2. **Does it still make sense with `task` alone?** This plugin depends on `task`,
   and `task` must not know the factory exists. So a `task` setting has to be
   worth setting by a human running `/task:task` by hand.

The rule earns its place by predicting the one mistake already made:

| Setting | Acted on by | Useful with `task` alone | Belongs to |
| :- | :- | :- | :- |
| `review_skill` | the AI review | no — `task` has no review phase | this plugin |
| `review_rounds` | the AI review | no | this plugin |
| a pull request host | the protocol, which opens the request | yes | `task` |
| `pr_host_url` as shipped in 0.4.0 | **nothing** | — | nowhere; removed |

**CI and Sonar are this plugin's, and "URL" is the wrong unit for them.** Whether
there is a setting at all depends on `create_pull_request`:

| | `create_pull_request: true` | `create_pull_request: false` |
| :- | :- | :- |
| The setting | **none.** The checks hang off the request, and `gh pr checks` reads them with the credentials `gh` already holds | one URL per system, and a token the factory would hold |
| Reading and reporting the result | this plugin | this plugin |

So two separable things, both landing here: the **setting**, needed only in the
right-hand column, and the **reading**, needed in both. They can part company —
`task` could read `gh pr checks` at `approved` → `done` while owning no CI
setting at all, because with a request there is no setting to own.

A failing check **gates `in_review`.** The loop in `### Signals` below waits for the
checks before the status is set, so a task reaches `in_review` only with every check
green, or with its failure recorded once the fix budget is spent. The protocol's gate
(`task-plugin`, `in_progress` → `in_review`) requires that. The status that would
still follow, `in_review` → `approved`, stays a human's.

What a build failure the factory *can* see in time still does is unchanged: a
test or build that fails while the factory is working stops the pass, as it
always has.

### Signals: what else reads the work

Two kinds of opinion reach the factory's work before a human sees it, and they
are different mechanisms:

| | A reviewer | A check |
| :- | :- | :- |
| Who runs it | the factory, here | the host, after the push |
| When the answer exists | inside the transition, synchronously | pending when `in_review` is set |
| What the factory does | runs it, reads findings, fixes, runs again | waits for it, reads it, fixes, pushes again |
| Configuration | `review_skill`, a list | none: `gh` holds the credential |

**Reviewers are a list.** `review_skill` takes a comma-separated list, and the
reviewers run one after another on the same diff. Rounds apply to the list as a
whole. A reviewer that is missing is skipped with a note.

**Checks are read through the request.** With `create_pull_request` on, the checks
hang off the request, and `gh pr checks <url>` reads them with the credential `gh`
already holds. Nothing is configured and no token reaches the factory. With requests
off there is no check to read, and nothing here changes that.

**The loop.** After the request is opened and before `in_review` is set, the factory
waits for the checks, triages a failure like a review finding, fixes what is in
scope, pushes, and waits again. The wait is bounded at 20 minutes, and the fix
rounds have their own budget of 2 **in total per task, across passes**, apart from
`review_rounds`. The loop runs until the checks are green or the budget is spent. A
check that does not settle or cannot be read leaves the task at `in_progress`, and the
next pass resumes it at the loop. A red check once the budget is spent goes to
`in_review` with the failure recorded. Only a local test or build failure stops the
pass.

**A signal never moves a status.** A red check does not set `changes_requested`
and a green one does not set `approved`. The status it would gate is a human's,
as the **Which plugin owns a setting** section says. The factory acts on the code,
never on the status.

The 20-minute limit and the budget of 2 are fixed values in the skill text. A
project that needs different values is waiting on the setting's home, which is
still open.

### Asking the host about an open review

A task at `in_review` or `cancelled` with a `pr:` line gets one read-only query per
pass and per status view: `gh pr view <url> --json state,mergeable`. An `in_review`
task also gets one `gh pr checks <url>` for its verdict, so that task makes two
read-only calls and a `cancelled` one makes one. The URL comes from the task file,
never from the branch name, since a branch can be deleted once its request merges.

The answer is reported, not acted on. A merged request is said to be merged on the
host and stops there. The step after it is the protocol's to define, and the
protocol changed between versions, so the factory's text does not state it. A
conflicting request is reported as conflicting, and the conflict is not fixed here.
That is the `merge master` question, and a conflict goes to a human.

A `cancelled` task with an open request is reported as open and no longer valid. The
factory never closes it. Closing a request is the human's, the same as the status.

If the host cannot be reached, the line prints as it would offline, with one note
that the request states are unknown, and the pass goes on.

## The two skills

* `/dark-factory:factory-status` — read-only. What waits on the factory, what
  waits on a human. Changes nothing.
* `/dark-factory:run-factory` — one pass. Given a task name,
  `/dark-factory:run-factory <task>` advances that one task and nothing else,
  which is how a single change is tested without waiting for a whole pass. The
  pre-flight and the report are the same, and a named run does no housekeeping.

A pass is deliberately small. It does **at most one model task**: one plan written,
or one task implemented or fixed. A task left at `in_progress` goes first, and
otherwise the highest-priority one is taken. Before that it does all the
**housekeeping** that is due, with no limit: landing `approved` tasks, moving
`in_review` tasks whose request merged, and deleting the local branch of a
`cancelled` task. Housekeeping is git and `gh` work and cheap. The model task is
where the cost and the 20-minute check wait are, so a pass never takes two. A pass
commits as the protocol says, and **stops the whole pass** at the first failing
test, failed build or git error. It ends with one line per task it touched (`<id>: <from> → <to>`) and one
line per task waiting on a human, so the log of a long run reads as the factory's
history.

What a pass never does: start a `draft`, clear a `plan_review`, set `approved` or
`cancelled`, merge a pull request, or revert, reset and force-push.

A backlog entry needs no task file to be picked up. The status in its brackets is
the whole signal: give an entry `planning` and the next pass creates its task
file and plans it. `/task:init` and the `task` plugin's `next-task` skill still
create task files when a human wants one made by hand; nothing waits for them.

## Where task state lives

**`main` is the state.** "`main`" here means the `main_branch` key from `Tasks.md`,
which defaults to `main`; set it for a backlog on `master` or `develop`. With
`commit_state_changes: true` a task file and its
backlog brackets live on `main` at every transition, and a task branch carries
work only — it never writes `Tasks.md` or a task file. The protocol's **Where the
state lives** is the rule; this section only says what it means for a pass.

Before it reads anything, a pass fetches `origin` and compares `main` with it. Local
`main` can be behind, and then the pass fast-forwards it, which is the only write.
Local `main` can be ahead, with status commits nothing pushed, and then the pass
reports how many. If the two have diverged, which is normal once a request merges
(local has status commits, the host has its squash), the pass merges `origin/main`
into `main`. A merge keeps every commit on both sides, so the status history
survives. A conflict under `docs/tasks/` is state, and local's side is kept, since
local `main` is the state. A conflict anywhere else aborts the merge and stops the
pass with the files named. Rebasing and pushing are the human's, so the pass never
does them.

Keeping local's side keeps local's **whole file**. If the host also changed another
part of that file, for example a backlog entry added to `Tasks.md` through a pull
request, that change is dropped without an error. The merge commit still has both
parents, so the change can be recovered, and the report names the file. Conflicts
like this no longer come from the cut point: a task branch is cut from
`origin/<main_branch>` when that exists, so the unpushed status commits on local
`main` stay out of the request, and the host's squash brings only the task's code.
A task branch cut from local `main` would carry those status commits back in.

It means the pre-flight reads one copy. A pass reads `main`, which is where it
already reads the backlog, and writes the status there too: the code is committed
on the branch, then `main` gets the status, the brackets, `## AI review` and
`## How to review` — the sections that describe the branch rather than living in
it. Nothing reads another branch's task file, so there are never two copies to
reconcile and the merge has nothing to resolve in `docs/tasks/`.

For a human reviewing with requests off, the work to read is the branch diff and
the status to set is on `main`. Typing `approved` into a branch's copy of the task
file is not heard, because nothing reads it.

This was once the other way round: the factory read a branch's copy, on the
grounds that review happens on the branch. The protocol settled it the other way
in `task` 0.12.0, and this plugin follows the protocol.

## The AI review

Nothing read the factory's work before a human did, so every typo arrived at the
human gate. The factory therefore reviews its own diff on the way into
`in_review` — from `in_progress` and from `changes_requested` alike. It is a step
inside a transition the factory already owns, **not** a new status: the `task`
protocol owns the statuses, and `in_review` → `approved` is still a human's.

Which reviewer runs is `review_skill`, `auto` by default, and `auto` takes the
first one installed:

1. a `code-review` skill — the built-in `/code-review`, or the project's own;
2. the project's own `review` or `test` skill;
3. `ponytail:ponytail-review`;
4. none of them → the factory reads the diff itself against the task's plan.

So the phase works with no extra plugin installed, and a project that has a
reviewer it trusts gets that one. A reviewer that errors falls back to the fourth
option instead of stopping the pass.

What happens to a finding depends on the task it came from:

| Finding | What the factory does |
| :- | :- |
| In the task's scope | Fixes it, commits, and re-reviews — at most `review_rounds` cycles (2 by default) |
| Out of the task's scope | Leaves the code alone and records it in the task file for the human |
| Still open when the rounds run out | Sets `in_review` anyway, with the finding recorded: the human decides at the gate |

Each round is one line in the task file's `## AI review` section — the reviewer,
the count, what was fixed in which commit, what was left — so the human reading
the gate sees what the machine already caught. An unfixed finding never stops a
pass; a failing test or build met while fixing one still does.

Before the review runs, a branch that `main` has moved past is brought up to date
with a merge, never a rebase, so the review sees the code that will land. A conflict
is resolved by the factory, and the review then reads the resolution. The one
exception is a `"version"` line in `plugin.json`, which takes the higher version.
Nothing here rewrites history or pushes: the merge is committed on the branch, and
pushing is the normal request step.

## Run it unattended

Repetition is the caller's job, and there are three ways to do it — all of them
best inside a container:

| Trigger | Command | Good for |
| :- | :- | :- |
| Interactive loop | `/loop 30m /dark-factory:run-factory` | Watching it work in a session you keep open |
| Headless | `claude -p "/dark-factory:run-factory"` from a shell loop or cron | A long unattended run |
| Cloud | `/schedule` a recurring agent that runs `/dark-factory:run-factory` | No machine of yours stays on |

The headless form is the one to put under a scheduler:

```sh
while true; do
  claude -p "/dark-factory:run-factory"
  sleep 1800
done
```

## What it does not solve

* **Review is still yours.** The AI review is a pre-filter: it catches what a
  reviewer skill catches and writes down what it left, and it never sets
  `approved`. The factory writes `## AI review` and `## How to review` into each
  task file, but nothing checks that anybody followed them. A status reaching
  `approved` is the only signal.
* **A plan is only as good as the backlog entry.** Two lines of description give
  a two-line plan.
* **It stops rather than guesses.** A missing answer in a plan, a dirty tree, a
  failing test: the pass ends and says so. That is the behaviour to want, and it
  means a factory left alone can be idle for a reason you only see in its log.

## A worked setup

[`dark-factory-demo`](https://github.com/markoniemi/dark-factory-demo) is a
project wired to this plugin: the marketplace entry in `.claude/settings.json`, an
`sbxenv.yaml` for the sandbox, and a `docs/tasks/` backlog the factory works on.
