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

### use agents [cancelled, low]

file: [use-agents.md](use-agents.md)

- factory will probably use agents. Should there be a config for using agents? Or should that config be in task-plugin?

### init skill [plan_review, low]

file: [init-skill.md](init-skill.md)

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?


### one implementation task per pass [in_progress, medium]

file: [one-implementation-task-per-pass.md](one-implementation-task-per-pass.md)

A pass that takes up to `max_tasks_per_run` (default 3) tasks costs too much and
runs too long, mostly because of the check loop: up to 20 minutes per task, in a
row. Running the tasks as parallel agents was considered and dropped (see the
cancelled `use agents`). Instead, a pass should do at most one task's model work,
plus whatever housekeeping is due.

* **Housekeeping, every pass, no limit:** `approved` → `done`, `in_review` with a
  merged request → `done`, and the cleanup when a `cancelled` task is picked up.
  This is git and `gh` work, cheap and mechanical.
* **At most one model task per pass:** one of `planning`, `planned`,
  `changes_requested` or `in_progress`. Writing a plan counts as that one task. A
  task left at `in_progress` goes first, so a pass finishes old work before it
  starts new work.
* **`max_tasks_per_run` is removed.** The fixed limit of one replaces it. It is
  mentioned in `plugin.json`, `run-factory/SKILL.md`, `docs/DarkFactory.md` and
  `docs/SkillSize.md`.
