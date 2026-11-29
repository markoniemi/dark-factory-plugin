---
create_branch: true
create_pull_request: false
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

### pull-request url [planned, medium]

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


