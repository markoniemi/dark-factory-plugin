---
id: config-for-branch
status: in_progress
priority: high
kind: task
branch: task/config-for-branch
---

The factory names `main` in its commands and its reading of the state. The protocol
now has a `main_branch` key in the `Tasks.md` frontmatter (default `main`), so a
backlog on `master` or `develop` can run.

- Read `main_branch` from the frontmatter of `docs/tasks/Tasks.md`, default `main`,
  validated as the protocol says (`git check-ref-format --branch`, and the branch must
  exist locally). A bad value stops the pass and is reported.
- Use it everywhere the factory writes or reads `main`: the housekeeping commits, the
  `approved` → `done` merge, the base of a request, and the check that a backlog has
  `commit_state_changes` on.
- The rule "`main` is the state" in `docs/DarkFactory.md` and the run-factory skill
  reads as "the `main_branch` branch".
- Depends on the protocol entry `config for branch` in `task-plugin`, which defines the
  key. That entry is done and the key is in `task-plugin`'s SKILL.md.
- Verification: a throwaway repo on `master` runs one full pass. The same repo with
  `main_branch` unset behaves as before.
