---
id: one-implementation-task-per-pass
status: in_progress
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
