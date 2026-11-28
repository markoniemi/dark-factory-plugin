---
id: review
status: done
priority: high
kind: task
branch: task/review
---

The dark factory requires an AI-based review phase: today the only review is the
human gate at `in_review`, so nothing reads the factory's own work before a human
does.

Open question from the backlog entry: should the review use a `review`, `test` or
`ponytail-review` skill if one exists?

# Implementation Plan

## Where the phase belongs

`dark-factory` adds no rules to the `task` protocol, and the protocol is the only
source of statuses. So the AI review is **not** a new status and **not** a new
transition: it is a step inside the transition the factory already owns,
`in_progress` → `in_review`, run after the code, tests and docs are committed and
before `in_review` is set. The human gate `in_review` → `approved` is untouched —
the AI review is a pre-filter that makes the human's read cheaper, not a
substitute for it.

The phase is skipped when the task committed no code (a decision record), because
there is no diff to review.

## Steps

1. **Plugin configuration** — add two keys to
   `plugins/dark-factory/.claude-plugin/plugin.json` `userConfig`:
   * `review_skill`, string, default `auto`. `auto` resolves the reviewer as step
     2 describes; any other value is a skill or slash command name the factory
     invokes verbatim; `off` skips the phase.
   * `review_rounds`, number, default `2` (answer 1). The most review → fix cycles
     one task may run, so a disagreeing reviewer cannot loop a pass forever.
2. **Reviewer resolution** for `review_skill: auto`, first match wins (answer 3:
   `code-review` always wins):
   1. a `code-review` skill, the built-in one or a project's own;
   2. a project-local `review` or `test` skill (`.claude/skills/`, or a plugin
      skill the project installs) — answer 4: a `test` skill counts as a reviewer,
      and the phase adds no separate test-suite step;
   3. `ponytail:ponytail-review`;
   4. no reviewer installed → the factory reviews the diff itself: read the task
      file's plan, read `git diff main...HEAD` (or the task's commits on `main`),
      and list findings. This fallback keeps the phase working with no extra
      plugin installed.

   The resolved reviewer is named in the report and in the task file, so a log
   says which one ran.
3. **Run the review** in `run-factory`'s `in_progress` → `in_review` step: invoke
   the reviewer on the task's commits, then triage its findings against the task
   file's plan and description.
   * A finding inside the task's scope → fix it, commit on the task branch (or
     `main` with `create_branch` off), and count the round.
   * A finding outside the task's scope → do not fix it; record it in the task
     file so the human sees it at the gate. This task only records them; turning a
     finding into a backlog entry is new work, and entering new work is a human's.
   * `review_rounds` exhausted with in-scope findings still open → set `in_review`
     anyway with the open findings recorded, and let the human decide at the gate
     (answer 2). The pass is not stopped: an unfixed finding is a review result,
     not a build failure.
   * The reviewer itself failing to run (not installed, errors) → fall back to
     step 2.4 rather than stopping the pass.
4. **Record it in the task file** — append a `## AI review` section above
   `## How to review`, one line per round: the reviewer that ran, how many
   findings, what was fixed (with the commit), and what was left out of scope.
   Zero findings is also a line, so the section always exists when the phase ran.
5. **Write the skill text** — `plugins/dark-factory/skills/run-factory/SKILL.md`:
   the new section, the two config keys in the `max_tasks_per_run` /
   `require_sandbox` style, and a line in **What the factory never does** saying
   the AI review never sets `approved`.
6. **`factory-status`** — no change: it reports statuses, and no status is added.
   Confirm by reading it.
7. **Documentation** — `docs/DarkFactory.md`: an `## AI review` section (what runs,
   the resolution order, the round limit), the two new rows in the configuration
   table, and a rewrite of the **What it does not solve** bullet "Review is still
   yours" so it says the AI review is a pre-filter and the `approved` signal is
   still only a human's. `README.md`: one guardrail line.

## Verification

This repository is a markdown-only plugin: there is no build and no unit test
harness, so step 5 and 7 are proved by reading, and the behaviour is proved by
running `/dark-factory:run-factory` on a task in a project that has a backlog
(`dark-factory-demo`). `## How to review` will say exactly that, and will not
claim a test run that does not exist.

## Open questions

1. **`review_rounds` default** — the plan takes `1` (review, fix once, then the
   human reads it). `2` buys a re-review of the fixes at the cost of more tokens
   per task. Which?
2. **Round limit exhausted** — the plan stops the pass and leaves the task
   `in_progress`. The alternative is to set `in_review` anyway with the open
   findings recorded, letting the human decide. Stopping is the factory's existing
   habit; confirm it is wanted here.
3. **Reviewer resolution order** — step 2 prefers a project's own review skill over
   the built-in `/code-review`, and `ponytail:ponytail-review` last. Is that the
   intended precedence, or should `/code-review` always win when it is available?
4. **Scope of the backlog entry's "test"** — step 2.1 treats a project `test` skill
   as a reviewer. If "test" meant instead that the factory should run the project's
   test suite as part of the phase, that is a separate step and belongs in the
   plan explicitly.

### answers 

- out of scope findings could be new tasks.
1. 2
2. in_review
3. code-review skill should always win
4. test skill as a reviewer

## AI review

* Round 1 — reviewer: the factory reading its own diff (resolution step 4; this
  work ran through `/task:task`, not `run-factory`, and no reviewer skill was
  invoked). 1 finding, in scope: `docs/DarkFactory.md` still said "Two settings
  belong to this plugin" after the config table grew to four. Fixed in the
  `## How to review` commit. Nothing left out of scope.

## How to review

Nothing is pushed (`create_pull_request: false`), so the work is the branch
`task/review`, two commits on `main` plus one on the branch.

1. Read the plan's answers section in this file, then
   `git diff main...task/review -- plugins/dark-factory/skills/run-factory/SKILL.md`.
   Check the new `## The AI review` section against the four answers: rounds
   default 2, a `code-review` skill first in the resolution order, a `test` skill
   as a reviewer, and an exhausted round limit reaching `in_review` anyway.
2. `git diff main...task/review -- plugins/dark-factory/.claude-plugin/plugin.json`
   — `review_skill` (`auto`) and `review_rounds` (`2`). It parses:

   ```
   Get-Content plugins\dark-factory\.claude-plugin\plugin.json -Raw | ConvertFrom-Json
   ```

   Run here, no error.
3. `git diff main...task/review -- docs/DarkFactory.md README.md` — the `## The AI
   review` section, two rows in the configuration table, and the rewritten
   "Review is still yours" bullet.
4. `plugins/dark-factory/skills/factory-status/SKILL.md` is unchanged on purpose:
   it lists statuses, and no status was added. Read it to confirm.

Not run: the factory has not executed the new phase end to end. That needs a pass
in a project with a backlog inside a sandbox (`dark-factory-demo`), and this
repository has no test harness to prove it instead — it is markdown and JSON only.

The branch's implementation commit carries the pending move of `plugin.json` and
`run-factory/SKILL.md` under `plugins/`, because those two files were already
staged as renames when the task started; the `factory-status` rename and
`marketplace.json` are still uncommitted on `main`.