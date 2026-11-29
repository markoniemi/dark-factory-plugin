---
create_branch: true
create_pull_request: false
squash_on_merge: true
commit_state_changes: false
---

# Task Backlog

Inbox for new tasks. A human adds an entry; the AI turns it into a task file. See
`README.md` for how. The rules come from the `task` plugin, not from this
directory.

The frontmatter above is this project's configuration. `create_branch` decides
whether a task may have its own branch; `create_pull_request` decides whether
reaching `in_review` opens a pull request on GitHub, or a merge request on GitLab;
`squash_on_merge` decides whether merging a task branch squashes it into one
commit. The first two are ceilings: `false` takes the thing away from every task,
whatever else is written down. Edit them here and the next task follows them.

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
* `planned` - cleared to implement. Either a plan is written and waiting for a
  human to verify it, or you set `planned` yourself **with no plan** in the task
  file, which waives the plan and tells the AI to go straight to the code.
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

### review [done, high]

file: [review.md](review.md)

- dark factory requires ai based review phase
- should review use a review, test or ponytail-review skill if it exists

### bug: task state is invisible from main [draft, high]

A task's status commit goes where the work lives — the task branch — while the
backlog the factory reads lives on `main`. With `create_pull_request: false`
nothing is pushed either, so between `in_progress` and the merge the two never
meet: `main` still says `planned` for a task that is `in_review`, and the next
pass would implement it a second time. Reviewing on the branch makes it worse,
because that is where a human sets `approved` and the factory never looks there.

Two halves, and the task has to decide where each belongs (this plugin, or
upstream in `task`):

- **Writing** — when the factory reaches `in_review`, the status and the backlog
  brackets should also be visible on `main`, so a pass reading `main` knows the
  task is at a human gate and skips it.
- **Reading** — before touching a task that names a branch, the factory should
  read that branch's task file and brackets (and the pull request, when requests
  are on), because that is where the human's `approved` or `changes_requested`
  lands.

Found by running two passes: `run single task` and `remove require sbx` both sat
at `in_review` on their branches while `main` read `planned`, and the human's
`approved` was only in the branches' brackets.

### bug: fileless entries never run [planned, high]

`run-factory` says it never picks up a backlog entry without a `file:` line,
because "no human has given it a status beyond `draft`". That reason is wrong: a
human can set an entry to `planning` or `planned` and the entry still has no task
file until something creates one. The literal rule therefore makes a pass do
nothing, whatever statuses the backlog carries â€” the factory is idle for a reason
only visible in its own skill text. The gate should be the **status**, not the
`file:` line: a `planning` or `planned` entry with no task file is the protocol's
own case 2, which creates the file and continues.

- Found by running `/dark-factory:run-factory` on this repository's backlog, where
  all nine open entries were `planning` with no task file.
- Decide what `next-task` is still for once the pass creates missing task files.

### run single task [done, high]

file: [run-single-task.md](run-single-task.md)

For testing it might be usefult to be able to run single task. Do we need a skill for that, or is it possible to use /run-factory and name the task to complete?

### remove require sbx [done, high]

file: [remove-require-sbx.md](remove-require-sbx.md)

- sbx is not in the scope of dark-factory-plugin.ca

### pull-request url [planning, medium]

file: [pull-request-url.md](pull-request-url.md)

- factory creates pull-requests, need url for prs

### CI/CD url [planning, medium]

If there is CI/CD, its result must be part of review. Need url and auth method.

### Sonar url [planning, medium]

If there is sonarqube, its result must be part of review. Need url and auth method.

### merge master [planning, medium]

When the factory is running, it may be necessary to merge from master before the review. This could be a config.

### different reviewers [planning, low]

- should the be a list of different reviewers? 

### use agents [planning, low]

- factory will probably use agents. Should there be a config for using agents? Or should that config be in task-plugin?

### init skill [planning, low]

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?

