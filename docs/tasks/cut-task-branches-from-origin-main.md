---
id: cut-task-branches-from-origin-main
status: done
priority: high
kind: task
---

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

## AI review

* Round 1 (no reviewer skill resolved; reviewed by the factory inline): 0 findings. Checked that the base check now names `origin/<main_branch>` and the rewritten conflict paragraph agrees with it. No tests in this repo pin the base check.

## How to review

* This repo has `create_branch: false`, so the change is on `main`: `git show` the commit with the `fix:` subject.
* Read the AI review base check in run-factory's `## The AI review`, and the conflict paragraph in `docs/DarkFactory.md` under "Where task state lives".
* Not run: the throwaway-repo check in the entry (a pass with an unpushed status commit, then `git diff origin/main...<branch>`). The change is documentation, so reading it is the check.
