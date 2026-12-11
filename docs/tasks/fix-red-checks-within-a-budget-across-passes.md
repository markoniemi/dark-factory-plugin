---
id: fix-red-checks-within-a-budget-across-passes
status: done
priority: medium
kind: task
branch: task/fix-red-checks-within-a-budget-across-passes
pr: https://github.com/markoniemi/dark-factory-plugin/pull/12
---

Depends on the protocol entry `only green checks reach in_review` in `task-plugin`,
which sets the gate: `in_review` only when every check is green, or red with
`checks failing: <names>` recorded in the task file. This entry is the factory's side.

- Today `run-factory`'s check loop does 2 fix rounds, then sets `in_review` even when
  red. The gate above forbids that, so the loop must change.
- The budget is the factory's own: 2 remote fix rounds in total per task, counted
  across passes. It resets on no pass, because a red task left at `in_progress` would
  otherwise retry forever.
- Where the counter lives is the factory's choice, not the protocol's. Use a line in
  the task file that only the factory writes, for example `## Check loop`, so the
  protocol never reads it.
- Red with budget left â†’ stay `in_progress`, record `checks failing: <names>` and the
  rounds used, and let the next pass continue, since `in_progress` is already first in
  line.
- Red with no budget left â†’ `in_review` with the failure recorded, the only red path
  the gate allows. The report line flags it.
- Housekeeping stays read-only: it reports red checks on `in_review` tasks and never
  fixes them.
- Verification: a request with one failing check, run the pass twice. Pass 1 uses its
  rounds and stays `in_progress`. Pass 2 finds the budget spent and sets `in_review`
  with the failure recorded. Needs a request-enabled project.

# Implementation Plan

Scope: the factory side only. The gate itself is in `task-plugin` (commits `0ee061f`
and `9b8d12f` on its `main`). This plan changes `run-factory`, its doc, and nothing in
the protocol.

## Steps

1. **`plugins/dark-factory/skills/run-factory/SKILL.md`, `## The check loop`.**
   * Step 3 (budget): the budget is 2 remote fix rounds **in total per task**, not per
     pass. The count is read from the task file's `## Check loop` section before the
     loop starts, and written back after each round.
   * Add the pass-spanning state: a task that is red with budget left stays
     `in_progress`, and the loop ends for this pass with the state recorded.
   * The route order (line 172-174) ends with "set `in_review`" only on green or on a
     spent budget. Write that condition in place of the unconditional "then set
     `in_review`".
   * Last paragraph (line 192-194): replace "it reaches `in_review` recorded" with the
     two outcomes above.
2. **`## The check loop` step 4 and 5** (timeout and unreadable host): see open
   question 1 and 2. Whatever is chosen, the text must say they are not green, so the
   gate still holds.
3. **`## The pass`, report**: a `in_progress` task that stays red prints
   `waiting: checks failing, <n> rounds left`. A `in_review` task that reached it
   spent the budget and says so.
4. **`docs/DarkFactory.md`**: three stale spots.
   * Lines 146-150: "records, it does not gate" and "a pass reads them later, on a task
     already at `in_review`". Both were true before the loop existed in the factory and
     are false now. Replace with one sentence pointing at the check-loop section.
   * Line 181: "rounds have their own budget of 2" â€” add "in total across passes".
   * Line 310: "Sets `in_review` anyway" â€” replace with "stays `in_progress` while
     budget is left; sets `in_review` with the failure recorded once it is spent".
5. **Task file counter format**: the `## Check loop` section, one line per round:
   `pass <date>: round <n>, <checks failing or green>`. Written only by the factory, on
   `main`, with the rest of the task file.
6. **Tasks.md entry**: replace "Depends on the protocol entry `only green checks reach
   in_review` in `task-plugin`" with the commit refs. That entry was cleaned from
   `task-plugin` after it landed, so the name no longer resolves.
7. **Version**: bump the plugin's version if the repo convention bumps on behaviour
   change. Check `git log` for the last bump before deciding.

## Open questions for a human

1. **Timeout: checks still pending after 20 minutes.** Stay `in_progress` and retry on
   the next pass (recommended; green is unknown, so it is not a gate pass), or set
   `in_review` with "checks never settled" recorded (the old behaviour). The first can
   hold the one model slot on every pass if a check never ends.
2. **Unreadable host: `gh` missing, unauthenticated or unreachable.** Stay
   `in_progress` and retry every pass (recommended; nothing is known to be red, so no
   round is spent), or set `in_review` with "checks unreadable" recorded. The first
   blocks the task until `gh` works again, which is what a broken host should do.
3. Confirm the counter format in step 5 before it is written into the skill.

## Verification

- No test suite in this repo. Markdown only: grep `docs/` and `plugins/` for "anyway",
  "does not gate" and "reads them later". None should remain.
- The behaviour itself needs a real pass: this repo has `create_pull_request: true`, so
  a task with a failing check is the test. Run it twice, as the entry says. Not runnable
  until a task with a red check exists.

### Answers

1. retry on next pass
2. no round is spent
3. confirmed

## Check loop

(factory-written; the protocol never reads this section)

- Opened as PR #12. `gh pr checks` reported no checks (this repo has no CI), so the
  loop ended on its empty-checks exit with nothing red.

## AI review

* Round 1 (no reviewer skill resolved; reviewed by the factory inline): 0 findings.
  Checked that the gate, the cross-pass budget and the outcomes agree across
  `run-factory`'s check loop, its report, and `docs/DarkFactory.md`; and that the one
  stale "records, it does not gate" paragraph is gone.
* Base: `main` had not moved since the branch was cut (`2ab3c36` on the branch after
  `1bfeadd`), so no merge was needed.

## How to review

* Branch diff: `git diff main...task/fix-red-checks-within-a-budget-across-passes`
  (`2ab3c36`, `plugins/dark-factory/skills/run-factory/SKILL.md`,
  `docs/DarkFactory.md`, `plugins/dark-factory/.claude-plugin/plugin.json` 0.12.0 â†’ 0.13.0).
* Read the check loop, steps 3-5 and the closing paragraph of `## The check loop`. A
  red check with budget spent goes to `in_review` with the failure recorded; a pass that
  ends without a verdict stays `in_progress`.
* Not run: no test suite here, and the behaviour needs a live pass against a request
  with a failing check. Markdown grep only.
