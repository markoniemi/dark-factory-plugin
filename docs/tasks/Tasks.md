---
create_branch: false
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

### Sonar url [plan_review, medium]

file: [sonar-url.md](sonar-url.md)

If there is sonarqube, its result must be part of review. Need url and auth
method.

Depends on `review signals`, for the same reason as `CI/CD url`.

### init skill [plan_review, low]

file: [init-skill.md](init-skill.md)

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?


### bracket mirror follows the task file [cancelled, medium]

Human sets the task file; the brackets in `Tasks.md` are a mirror only.

- Housekeeping, every pass, no limit: for every entry whose task file exists, rewrite
  the bracket from the file's `status` and `priority` when they differ. Commit the
  change on `main` with the pass's bookkeeping.
- Never the other way round. A bracket edit is overwritten, not copied into the file.
- An entry with no task file is reported, not created: creation is the named-task path.
- Report every rewrite on the pass's report, so the change is visible.
- Depends on the protocol entry `task file is the only status` in `task-plugin`, which
  changes the Backlog mirror rule this relies on.
- Verification: change a bracket by hand, run a pass, and the bracket returns to the
  file's value. An entry with no file is reported and left alone.

### task: cut task branches from origin/main [done, high]

file: [cut-task-branches-from-origin-main.md](cut-task-branches-from-origin-main.md)

Option 2 from the `push main branch` plan in `task-plugin`. The factory's state commits
on `main` are not pushed by the factory, so a task branch cut from local `main` carries
them, and the host's squash then brings the same `docs/tasks/` changes back. Cutting
from `origin/main` keeps the request diff to the task's code.

- Cut point: the protocol's first commit on a task branch creates it from
  `origin/<main_branch>` when that exists, not from local `<main_branch>`. Depends on
  the protocol entry `push main branch` in `task-plugin`, which makes that change.
- `plugins/dark-factory/skills/run-factory/SKILL.md`, the AI review base check (about
  lines 121–123): compare with `origin/<main_branch>`, after the step 1a fetch, not with
  local `<main_branch>`. A remote squash the branch lacks must count as "main moved".
- `docs/DarkFactory.md`, "Where task state lives" (about lines 254–271): the paragraph
  that says conflicts are common while `main` is unpushed, and that pushing first avoids
  them, describes the old cut point. Rewrite it for the new one.
- Unchanged: step 1a (fast-forward, diverged merge, never push), the status commits on
  `main`, and `gh pr create --base <main_branch>`.
- Check first whether the factory repo has tests that pin the base check to local
  `main`, and update them in the same change.
- Verification: a throwaway repo with one unpushed status commit on local `main`. A pass
  cuts the task branch, and `git diff origin/main...<branch>` holds only the task's code,
  not the status commit. Repeat with that commit pushed, and the diff is the same.
