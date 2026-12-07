---
create_branch: true
create_pull_request: true
squash_on_merge: true
commit_state_changes: true
---

# Task Backlog

Inbox for new tasks. A human adds an entry; the AI turns it into a task file. See
`README.md` for how. The rules come from the `task` plugin, not from this
directory.

The frontmatter above is this project's configuration. `create_branch` decides
whether a task may have its own branch; `create_pull_request` decides whether
reaching `in_review` opens a pull request on GitHub, or a merge request on GitLab;
`squash_on_merge` decides whether merging a task branch squashes it into one
commit; `commit_state_changes` decides whether a status change is a commit of its
own, and with it whether the task file and these brackets live on `main` or
travel with the work on a branch. The first two are ceilings: `false` takes the
thing away from every task, whatever else is written down. Edit them here and the
next task follows them.

`commit_state_changes: true` is what the factory requires, and it is why `main`
can be read as the state: a branch carries work only. A pass refuses a backlog
that has it off.

Entry format: `### [<kind>: ]<short title> [<status>, <priority>]` plus a short
explanation. Once the AI has created the task file, it adds a `file: <link>` line
under the heading and keeps the brackets up to date as the status changes. An entry
is removed when its task is cleaned, so this file shows open work only.

Keep a heading short and plain: it becomes the task file's name, and the branch
name when the project uses branches.

Kinds, written before a colon, decide what the branch is called and nothing else:

* `feature: add a login page` - branch `feature/add-a-login-page`.
* `bug: duplicate invoice rows` - branch `bug/duplicate-invoice-rows`.
* `task: bump the version` - branch `task/bump-the-version`.

**No prefix means `task`.** The prefix is dropped from the file and branch name, so
`feature: add a login page` gives `add-a-login-page.md`. A word before a colon that
is not one of the three is simply part of the title.

Statuses:

* `draft` - written down, not planned yet.
* `planning` - a human asked the AI to plan it.
* `plan_review` - the AI wrote a plan and is waiting for you to accept it. Set
  `planned` to accept it, or `planning` to send it back for a rewrite.
* `planned` - cleared to implement, and only ever set by you: from `plan_review`
  once you accepted the plan, or straight from `draft` **with no plan** in the
  task file, which waives planning and tells the AI to go straight to the code.
* `in_progress` - the AI is implementing it.
* `in_review` - the implementation is ready, waiting for review.
* `changes_requested` - review asked for changes.
* `approved` - review passed, ready to land.
* `done` - merged, or committed on `main` when the project uses no branches.
* `cancelled` - it will not happen, or it happened and was reverted. Yours to set,
  from any status but `done`, and nothing comes back out of it. The AI deletes the
  task's unmerged branch and leaves anything already on `main` alone.

Priorities: `high` | `medium` | `low`.

---

## Backlog

### feature: review signals [done, medium]

file: [review-signals.md](review-signals.md)

Today one thing reads the factory's work before a human does: the AI review, one
reviewer resolved from `review_skill`. CI results, a Sonar verdict and a second
reviewer are all the same missing idea — **something other than the human has an
opinion about this branch, and the factory should carry it to the gate.** Planned
separately they would each invent their own configuration; this entry settles the
shape once.

In scope:

- **The signal schema.** What a signal is (a kind, where it lives, how it is
  read), and where the list of them is configured.
- **A list of reviewers**, which is `review_skill` becoming many instead of one.
  The resolution order and `review_rounds` already exist; this extends them.

Two questions the plan must answer, because no existing task has:

- **Auth.** `pull-request url` ruled authentication out of scope and was right to:
  `gh` and `glab` hold their own credentials outside the factory. A CI or Sonar
  API call does not, so the factory would hold a token. That answer cannot be
  inherited.
- **Gate or record?** The AI review's precedent is that an unfixed finding still
  reaches `in_review` with the finding written down, and only a failing test or
  build stops a pass. Does a red CI run follow that, or block? This decides
  whether signals are informational or a gate, which is the whole design.

Out of scope: the signal kinds themselves. `CI/CD url` and `Sonar url` follow
once the schema exists.

### CI/CD url [plan_review, medium]

file: [ci-cd-url.md](ci-cd-url.md)

If there is CI/CD, its result must be part of review. Need url and auth method.

Depends on `review signals`: this is one signal kind slotted into the schema that
task settles. Plan it after that one, or it invents a configuration the schema
then contradicts.

### Sonar url [plan_review, medium]

file: [sonar-url.md](sonar-url.md)

If there is sonarqube, its result must be part of review. Need url and auth
method.

Depends on `review signals`, for the same reason as `CI/CD url`.

### merge master [plan_review, medium]

file: [merge-master.md](merge-master.md)

When the factory is running, it may be necessary to merge from master before the review. This could be a config.

### use agents [plan_review, low]

file: [use-agents.md](use-agents.md)

- factory will probably use agents. Should there be a config for using agents? Or should that config be in task-plugin?

### init skill [plan_review, low]

file: [init-skill.md](init-skill.md)

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?

### in_review tasks report their request's state [done, medium]

file: [in-review-tasks-report-their-request-s-state.md](in-review-tasks-report-their-request-s-state.md)

Each pass reads the request of every `in_review` task that has a `pr:` line, and
reports its state on that task's line: merged, closed without merging, conflicting
with `main`, or checks failing. Reporting only. A merged request does not set
`approved`, and a conflict is not fixed here.

A `cancelled` task that still has an open request is reported as an open request
that is no longer valid, so a human can close it. The factory does not close it.

This widens the query step of `bug: merged but not approved is invisible`, which was
cancelled. The conflict case is the `merge master` problem: merging a clean base is
the factory's, and a conflict goes to a human.

Protocol 0.18.0 changes the rule. With `create_pull_request` on, the merge is the
human's approval: the host records it, a merged request goes to `done` through the
agent, a rejected one to `changes_requested`, and the agent never writes `approved`.
The installed task-plugin on this machine is 0.15.0, which has no such route, so this
task is written against 0.18.0 and must not assume the enabled version.

### pre-flight syncs main with origin [done, medium]

file: [pre-flight-syncs-main-with-origin.md](pre-flight-syncs-main-with-origin.md)

The pass reads local `main`, and nothing fetches. The host's copy can be ahead: two
PRs merged on it while local `main` stayed where it was, so a pass reported a
merged request as still waiting. Local `main` can also be ahead of origin with state
commits nothing pushed, so the backlog on the host and the one the factory reads drift
apart on every pass.

The pre-flight should fetch first. If local `main` is only behind, fast-forward it. If
it has diverged, stop and report, naming the unpushed commits. Never merge or rebase
unattended, since local `main` holds the status history. Whether `main` gets pushed is
the human's call, so this task only reports it.

### run-factory follows the protocol's merged-request route [done, medium]

file: [run-factory-follows-the-protocol-s-merged-request-route.md](run-factory-follows-the-protocol-s-merged-request-route.md)

`run-factory` has no `in_review` row in its transition table, so a pass never acts on
a merged request even when the protocol gives the route. Once the protocol says a merged
request goes to `done`, the factory takes that route, and nothing else from `in_review`:
`approved` and `changes_requested` stay the human's.

The skill text, `docs/DarkFactory.md`, and the `What the factory never does` list all
say a human sets `approved` and the factory lands it, which is the pre-0.18.0 rule.
Dark-factory adds no rules of its own, so it follows the protocol. Update these
together, and only after the protocol version that has the route is the enabled one.

### resolve conflicts on a task branch [done, medium]

file: [resolve-conflicts-on-a-task-branch.md](resolve-conflicts-on-a-task-branch.md)

A task branch can conflict with `main` once `main` moves on, and then its request
cannot merge. This happened to PR #7 (`pre-flight syncs main with origin`): it went
`CONFLICTING` when PR #6 merged, because both edit `run-factory` and the manifest
version. Nothing brings the branch up to date with `main`, so a human has to.

The task should bring `main` into the branch and resolve what conflicts, so the
request can merge. Two shapes, and the entry does not choose:

* **Clean merge:** the factory merges `main` into the branch. This is the step
  `merge master` describes, so the two should be one task, not two.
* **Conflicting merge:** either the factory stops and names the files for a human,
  or it resolves them and runs the AI review on the resolution. Resolving code the
  factory did not write, without a human reading it, is a decision, so it belongs
  to the plan, not to this entry.

Version-number collisions in `plugin.json` are the common case. The rule for those
is the higher version wins, and the plan should say whether the factory applies it.

### sync main with origin merges state-only conflicts [in_progress, medium]

file: [sync-main-with-origin-merges-state-only-conflicts.md](sync-main-with-origin-merges-state-only-conflicts.md)

The pre-flight rule stops on a diverged `main`, and that is the normal state, not an
edge case. Local `main` gets a status commit at every transition, and the host gets
its own squash when a request merges. So after any merged PR the two diverge, and
every pass since PR #6 has stopped and needed a manual sync. `pre-flight syncs main
with origin` implemented the stop, and this entry changes it.

The plan that set the stop argued that a merge must never happen unattended, since
local `main` holds the status history. That was wrong. A merge keeps every commit on
both sides, and the only real risk is a conflict. The conflicts so far were all in
`docs/tasks`, which is state, not code.

The rule should become:

* **Diverged, conflicts only in `docs/tasks/`:** merge `origin/main` into `main`, keep
  local's side of each task file, and commit the merge.
* **Diverged, any other conflict:** `git merge --abort`, stop, and name the files.
* **Behind only:** fast-forward, as now.
* **Ahead only:** continue and report the unpushed count, as now.
* **Pushing stays the human's.** A merge leaves local ahead, not diverged, so the next
  pass continues and reports the count.