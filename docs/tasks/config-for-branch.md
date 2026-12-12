---
id: config-for-branch
status: done
priority: high
kind: task
branch: task/config-for-branch
pr: https://github.com/markoniemi/dark-factory-plugin/pull/13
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

## How to review

* Branch diff: `git diff main...task/config-for-branch` (`6ee6835`, the code change; the two task-file commits on `main` come with it).
* Check the run-factory skill's step 0, the sync and merge commands, and the DarkFactory.md paragraph on where state lives. `main` in prose now means `main_branch`.
* Not run: the verification in the entry, a throwaway repo on `master` with one full pass. No CI here, so the check loop ended on its empty-checks exit.

## AI review

* Round 1 (no reviewer skill resolved; reviewed by the factory inline): 0 findings. Checked that the literal git commands use `<main_branch>` and that the prose definition covers the rest.