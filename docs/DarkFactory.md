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
| `planning` → `planned` | Factory: writes the plan |
| `planned` → `in_progress` → `in_review` | Factory: code, tests, docs, the AI review, `## How to review` |
| `in_review` → `approved` / `changes_requested` | Human: reads the diff |
| `changes_requested` → `in_review` | Factory: fixes what the review asked |
| `approved` → `done` | Factory: merges the branch, or waits for the host to merge the request |
| any → `cancelled` | Human |

So a human's whole job is two columns of a backlog file: give a `draft` a status,
and read what comes back at `in_review`.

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
---
```

`create_pull_request: true` is the recommended setting for unattended work: every
change arrives as a reviewable request, and the factory never merges its own.
With it off, the factory commits on the task branch and a human reads the branch
instead.

Four settings belong to this plugin (`/plugin` → configure, or
`claude plugin configure dark-factory`):

| Option | Default | Means |
| :- | :- | :- |
| `max_tasks_per_run` | 3 | The most tasks one pass may advance |
| `require_sandbox` | on | Refuse to run outside a container sandbox |
| `review_skill` | `auto` | Which reviewer reads the factory's own work before `in_review`. `off` skips the phase; any other value is a skill or slash command invoked verbatim |
| `review_rounds` | 2 | The most review-and-fix cycles one task may run |

## The two skills

* `/dark-factory:factory-status` — read-only. What waits on the factory, what
  waits on a human. Changes nothing.
* `/dark-factory:run-factory` — one pass. Given a task name,
  `/dark-factory:run-factory <task>` advances that one task and nothing else,
  which is how a single change is tested without waiting for a whole pass. The
  pre-flight and the report are the same; `max_tasks_per_run` does not apply.

A pass is deliberately small. It takes the highest-priority actionable tasks, up
to `max_tasks_per_run`, advances each by one transition, commits as the protocol
says, and **stops the whole pass** at the first failing test, failed build or git
error. It ends with one line per task it touched (`<id>: <from> → <to>`) and one
line per task waiting on a human, so the log of a long run reads as the factory's
history.

What a pass never does: start a `draft`, set `approved` or `cancelled`, merge a
pull request, or revert, reset and force-push.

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

## Run it unattended

Repetition is the caller's job, and there are three ways to do it — all inside a
sandbox:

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

## Why the sandbox is not optional

Agents running unattended run without permission prompts — that is the point of
unattended work, and the reason it does not belong on your own machine. A
container sandbox is the boundary: the agent sees the project directory and a
network policy you chose, and nothing else. [Docker
Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`) is one such sandbox, and
it starts Claude Code as `claude --dangerously-skip-permissions`.

`run-factory` therefore checks before it does anything, and **fails closed**. Any
one of these is proof of a sandbox:

```sh
env | grep -Eq '^(SBX|SANDBOX)'
test -f /.dockerenv
grep -Eq 'docker|containerd' /proc/1/cgroup
```

No proof — including a host shell where none of the checks can run — and the pass
stops before it reads the backlog. Turning `require_sandbox` off is a deliberate
choice to run the factory on your own machine.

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
