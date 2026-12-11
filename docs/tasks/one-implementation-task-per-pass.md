---
id: one-implementation-task-per-pass
status: in_review
priority: medium
kind: task
branch: task/one-implementation-task-per-pass
---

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

## AI review

* Round 1 (no reviewer skill resolved; diff reviewed by the factory): 0 findings. The one-line `docs/SkillSize.md` change is accurate; no other `max_tasks_per_run` references remain outside this task file and `Tasks.md`, which name it on purpose.
* Base: `main` has not moved since the branch was cut (no merge needed).

## How to review

* Code for this task landed on `main` earlier as `536b376` (`one implementation task per pass (#11)`), so the branch carries only the last doc fix.
* Branch diff: `git diff main...task/one-implementation-task-per-pass` (one commit `0769f43`, `docs/SkillSize.md`: the `max_tasks_per_run` mention now says it was removed).
* Check that `run-factory/SKILL.md`, `plugin.json` and `docs/DarkFactory.md` no longer mention `max_tasks_per_run`, and the one-model-task rule in the task description matches `run-factory/SKILL.md`.
* No pull request was opened: this transition was taken without `create_pull_request`, by the human's choice (option 1).
