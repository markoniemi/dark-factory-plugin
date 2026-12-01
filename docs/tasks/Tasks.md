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

### bug: the clean tree rule deadlocks on backlog edits [cancelled, high]

file: [the-clean-tree-rule-deadlocks-on-backlog-edits.md](the-clean-tree-rule-deadlocks-on-backlog-edits.md)

The pre-flight refuses a dirty tree, and a human's status change lives in
`docs/tasks/Tasks.md`, so the edit that tells the factory what to do is the edit
that stops it. Every pass then reports the same one-line diff and moves nothing
until a human commits by hand — which is not unattended.

The rule has four reasons, and only the first survives for a backlog edit:

1. **Branch switching** — lazy branches mean a checkout mid-pass, and
   uncommitted changes either ride along into the task branch or make git refuse
   the checkout and kill the pass. This one is real.
2. **Commit contamination** — a factory commit would carry edits it did not
   write. The factory commits by explicit pathspec, not `git commit -a`, so this
   does not apply to a file it never names.
3. **False review claims** — `## How to review` says the work is the branch diff.
   A backlog status flip is not work; it is input.
4. **Nobody is watching** — failing early is cheap. True, but failing on the
   human's own instruction is not failing early, it is refusing to start.

So narrow it: dirty **outside** `docs/tasks/` stops the pass as it does today;
dirty **inside** `docs/tasks/` is the human's status input, which the backlog
mirror rule already says to read and work from — commit those edits as their own
commit first, then run the pass with a clean tree.

Decide where the narrowed rule belongs: this plugin's pre-flight, or upstream in
`task`, which owns the mirror rule the narrowing leans on.

### pull-request url [done, medium]

file: [pull-request-url.md](pull-request-url.md)

- factory creates pull-requests, need url for prs

### feature: review signals [plan_review, medium]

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

### CI/CD url [planning, medium]

If there is CI/CD, its result must be part of review. Need url and auth method.

Depends on `review signals`: this is one signal kind slotted into the schema that
task settles. Plan it after that one, or it invents a configuration the schema
then contradicts.

### Sonar url [planning, medium]

If there is sonarqube, its result must be part of review. Need url and auth
method.

Depends on `review signals`, for the same reason as `CI/CD url`.

### merge master [planning, medium]

When the factory is running, it may be necessary to merge from master before the review. This could be a config.

### use agents [planning, low]

- factory will probably use agents. Should there be a config for using agents? Or should that config be in task-plugin?

### init skill [planning, low]

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?

### reduce skill size [done, high]

file: [reduce-skill-size.md](reduce-skill-size.md)

- run ponytail plugin on code, write a report
- add to report how to shorten skill texts, use caveman plugin?

### bug: merged but not approved is invisible [cancelled, medium]

file: [merged-but-not-approved-is-invisible.md](merged-but-not-approved-is-invisible.md)

Finding 11, found while landing `reduce skill size` and not in that task's
report, which was already merged. A human merged request #1 on the host before
setting `approved`, and nothing noticed: the work was on `main`, the task file
still said `in_review`, and the branch still existed locally and on `origin`.

Why it matters. The task can sit at `in_review` for good. `factory-status` keeps
printing it under **Waiting on a human** with no hint that the merge already
happened, so the one gate left looks like real work instead of a formality. The
branch is never cleaned up either, because `approved` → `done` is what deletes
it. An unattended factory then reports a human gate that a human believes they
already cleared.

The cheap half. `factory-status` already reads the task file's `pr:` line, so
one `gh pr view <branch> --json state` per `in_review` task with a request turns
"waiting on you" into "merged, set `approved`". That stays read-only and changes
no status.

Two questions the plan must answer:

- **Report, or act?** Setting `approved` is a human's, so reporting is the
  conservative answer — but then the branch cleanup waits on a human too, and
  the whole point of `approved` → `done` was that the factory does it. Decide
  whether a merged request lets a pass skip the gate, or only say the gate is
  stale.
- **Whose rule is it?** This plugin's `factory-status`, or upstream in `task`,
  which owns `approved` → `done` and the host reference the check would use.
  Same split the clean-tree task hit.

Out of scope: merging anything. The factory never merges a request, and nothing
here changes that.


### location of review [done, high]

file: [location-of-review.md](location-of-review.md)

- is location of ci, pr, sonar in scope of factory plugin? or is it in scope of task-plugin?