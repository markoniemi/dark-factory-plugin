---
id: run-single-task
status: done
priority: high
kind: task
branch: task/run-single-task
---

For testing it might be usefult to be able to run single task. Do we need a skill
for that, or is it possible to use /run-factory and name the task to complete?

# Implementation Plan

## The answer to the entry's question

Neither a new skill nor `/run-factory` as it stands. `/task:task <name>` already
runs exactly one task's next transition â€” that is the single-task runner, and it
has been the one used to build every task in this repository so far. What it does
not do is the factory's pre-flight and report: no sandbox check, no clean-tree
check, no `<id>: <from> â†’ <to>` line.

So the cheapest thing that answers the entry is to let `run-factory` take an
argument. One skill, one set of pre-flight rules, and a pass of exactly one task.
No second skill to keep in step with the protocol.

## Steps

1. **`run-factory` takes an argument** â€” add an `ARGUMENTS` line to
   `plugins/dark-factory/skills/run-factory/SKILL.md` directly under the title:
   with no argument the pass works the backlog as it does today; with one, that
   argument names the only task the pass may touch.
2. **Matching** â€” match the argument the way the protocol's `/task:task` matches
   it: against the `Tasks.md` headings whole and with the kind prefix stripped,
   and against the task file names, case-insensitively, an unambiguous partial
   match being enough. Two candidates, or none â†’ stop and say which, because
   guessing which task to run unattended is worse than doing nothing.
3. **A task the factory does not own** â€” the named task is `draft`, `in_review` or
   `cancelled` â†’ do not nudge it. Say which gate it waits at and stop. This is the
   same rule as the backlog pass, stated for one task.
4. **What the argument does not change** â€” the sandbox check, the clean-tree check
   and the committing rules all stay. `max_tasks_per_run` is not consulted: a
   named run is one task by definition.
5. **The report** â€” one `<id>: <from> â†’ <to>` line, then the waiting-on-a-human
   line as today. A named run that moved nothing says so and names the gate.
6. **Documentation** â€” `docs/DarkFactory.md`: the argument in **The two skills**
   and one line in the unattended-triggers area saying a named run is the way to
   test a single task. `README.md`: the argument in the skill table.

## Verification

Markdown only, so there is nothing to unit test: the change is skill text. Prove
it by running `/dark-factory:run-factory <name>` against a task in
`dark-factory-demo` with `--plugin-dir` pointed at this working tree, and by
running it with a name that matches nothing to see it stop.

## Open questions

1. **Clean tree for a named run** â€” step 4 keeps the check. A dev loop often has a
   dirty tree, and that is exactly when a single named task is wanted. Keep it, or
   let a named run proceed on a dirty tree and say so in its report?
2. **A `done` task named explicitly** â€” nothing to do, so the plan reports "no
   transition" and stops. Worth a different message than a human gate?

Neither was answered before implementation, so both were built as the plan
proposed: the clean-tree check stays for a named run, and a named task with no
transition reports its gate or that it is already `done`. Changing either is a
line of skill text.

## AI review

* Round 1 â€” reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...task/run-single-task`. 0 findings: "Docs-only change
  (README, docs/DarkFactory.md, SKILL.md prose); no executable logic in the diff,
  and the renumbered steps are internally consistent." Nothing fixed, nothing left
  out of scope. No second round, because there were no fixes to re-review.

## How to review

Nothing is pushed (`create_pull_request: false`), so the work is the branch
`task/run-single-task`, one commit.

1. `git diff main...task/run-single-task -- plugins/dark-factory/skills/run-factory/SKILL.md`
   â€” the `ARGUMENTS` line under the title, and **The pass** now starting with the
   named-task case. Check the matching rules read the same as the protocol's
   (headings whole and prefix-stripped, file names, case-insensitive, unambiguous
   partial), and that a `draft`, `in_review` or `cancelled` named task is reported,
   not nudged.
2. Same diff, **Report** section: the named run's one line, and the "no transition"
   case.
3. `git diff main...task/run-single-task -- README.md docs/DarkFactory.md` â€” the
   argument in the skill table and in **The two skills**.

Not run: `/dark-factory:run-factory <name>` has not been executed with an
argument, because this pass is the no-argument form and the skill text under test
is the one the pass is running from. Prove it in `dark-factory-demo` with
`--plugin-dir` pointed here â€” a real name, then a name that matches nothing.
