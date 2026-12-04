---
id: resolve-conflicts-on-a-task-branch
status: in_review
priority: medium
kind: task
branch: task/resolve-conflicts-on-a-task-branch
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/9

A task branch can conflict with `main` once `main` moves on, and then its request
cannot merge. This happened to PR #7 (`pre-flight syncs main with origin`): it went
`CONFLICTING` when PR #6 merged, because both edit `run-factory` and the manifest
version. Nothing brings the branch up to date with `main`, so a human has to.

The task should bring `main` into the branch and resolve what conflicts, so the
request can merge. Two shapes, and the entry does not choose:

* **Clean merge:** the factory merges `main` into the branch. This is the step
  `merge master` describes, so the two should be one task, not two.
* **Conflicting merge:** either the factory stops and names the files for a human,
  or it resolves them and runs the AI review on the resolution. Resolving code the
  factory did not write, without a human reading it, is a decision, so it belongs
  to the plan, not to this entry.

Version-number collisions in `plugin.json` are the common case. The rule for those
is the higher version wins, and the plan should say whether the factory applies it.

# Implementation Plan

## Where the conflict can be fixed, under the protocol

The conflict appears on a request at `in_review`, and the factory does not act on an
`in_review` task. The protocol gives it exactly one route out of that state that
involves the branch's code: the human sets `changes_requested`, and the factory fixes
what was asked, commits, and sets `in_review` again (`changes_requested` →
`in_review`).

So the fix is not a new transition. It belongs to the existing one. A conflict with
`main` is a reason a human may give for `changes_requested`, and the factory's job
on that route is to bring `main` into the branch and resolve what conflicts. The
pass does nothing to an `in_review` task on its own, which is what the protocol and
`run-factory` both say.

A task that is still `in_progress` or `changes_requested` when `main` moves can be
brought up to date before its review, and the factory can do that with no human in
the loop. That is the clean-merge case, and it is the same step as `merge master`.

## What the evidence says

Both recent conflicts were the same kind, and the history shows it:

* **PR #7** conflicted on `plugin.json`, the version, where the branch had 0.8.0 and
  main had 0.7.0.
* **PR #8** conflicted on `plugin.json` again, where the branch had 0.9.0 and main
  had 0.8.0.

Neither conflicted in the text of `run-factory`, and both resolutions were the
higher version. So the evidence supports one narrow rule, and does not support
resolving code conflicts by the factory.

## Decisions

1. **Clean merge belongs in `merge master`.** One task, one step. This entry should
   be cancelled into `merge master`, or `merge master` absorbs it. Its plan is at
   `plan_review` with its own open questions, so the change is for a human to make.
2. **A version-only collision is resolved to the higher version.** This is mechanical
   and has been done by hand twice with the same result. The factory may apply it
   when, and only when, the only conflicting hunk is a `"version"` line in
   `plugin.json`. Any other conflict stops.
3. **Any other conflict stops the factory and is named for a human.** The factory does
   not write a resolution to code it did not write, because the review that would
   check it is the factory's own, and that is the pre-filter the protocol warns is
   not the human gate. This can be revisited after more evidence. It is not the first
   version.
4. **The fix rides `changes_requested`.** On an `in_review` task with a conflicting
   request, the factory does nothing until a human sets `changes_requested`. Then
   the route in the protocol applies: bring `main` in, resolve by rule 2 or stop by
   rule 3, commit, set `in_review`.

## Steps

1. **`run-factory` `## The AI review`** — before the reviewers run, a step: if `main`
   has moved since the branch was cut, merge it into the branch. If the only
   conflicting hunk is a `"version"` line in `plugin.json`, resolve it to the higher
   version. Any other conflict: abort the merge and stop the task, naming the files.
2. **`run-factory` `## The pass`** — no change. A conflicting `in_review` task is
   skipped like any other `in_review` task. Its conflict is reported, not fixed.
3. **Report** — an `in_review` task whose request is `CONFLICTING` says so on its line.
   This is the `in_review tasks report their request's state` task's job, which is
   already in review, so this step only confirms that it covers conflicts.
4. **`docs/DarkFactory.md`** — one paragraph under `## The AI review`: a version-only
   collision is resolved to the higher version, and any other conflict is for a human.

## Verification

The rule is testable against real history, with no new branch needed:

```
git show 555c82e:plugins/dark-factory/.claude-plugin/plugin.json
git show c73d2f7:plugins/dark-factory/.claude-plugin/plugin.json
```

The first is PR #7's branch head, which says 0.8.0. The second is `origin/main` at the
time PR #7 went `CONFLICTING`, which says 0.7.0. Both differ on one line, and the
resolution rule must produce the higher of the two, 0.8.0.

A throwaway branch proves the stop path: cut a branch, change one line of
`run-factory` on it and on `main` differently, then run step 1. Expected: abort,
name the file, change nothing.

## Open questions

1. **Cancel this entry into `merge master`?** Decision 1 says yes. The plan does not
   cancel it, because a `cancelled` status is the human's.
2. **Is the version-only rule right?** It resolves to the higher version, which is
   right for a line that only ever increases. Confirm, or say the factory should
   always stop on `plugin.json` so the human picks the number.
3. **Is stopping on a text conflict the right first version?** Decision 3 says yes.
   The alternative is for the factory to resolve and then review. Confirm.

### answers

1. yes
2. higher
3. factory should resolve any merge conflict

## AI review

* Round 1 — reviewer: `/code-review` (built-in, the `auto` choice), run at `low` on
  `main...task/resolve-conflicts-on-a-task-branch`. 2 findings. One important: the merge
  step's scope was not explicit, so it could be read as applying to a task already at
  `in_review`. Fixed in `b682e6c`: the step runs only on a route into `in_review` from
  `in_progress` or `changes_requested`. One nit, the same commit: the step relied on
  local `main` being current without saying so. Now it says the pass's sync has run
  first.
* Round 2 — `/code-review` (`low`) on `b682e6c` only. 0 findings.

## How to review

The work is on `task/resolve-conflicts-on-a-task-branch`, pull request #9: the change
(`ceda632`) and the round 1 fixes (`b682e6c`). Version 0.10.0. It changes the
factory's text and the manifest, not the protocol.

1. See the shape of it:

   ```
   git diff --stat main...task/resolve-conflicts-on-a-task-branch
   ```

   Three files: `docs/DarkFactory.md`, `plugin.json`, and `run-factory/SKILL.md`.

2. The new step sits before the reviewers in the AI review section, and it says it
   runs only on a route into `in_review`. Read it on the branch:

   ```
   git show task/resolve-conflicts-on-a-task-branch:plugins/dark-factory/skills/run-factory/SKILL.md
   ```

**Not run, and not provable here.** The conflict path, a text conflict resolved by the
factory, has not been run. This repository has no conflict to resolve right now, so the
version-only rule and the factory-resolves-text rule are stated but untested. The plan's
throwaway-branch check is the way to run it, and it has not been done.

**Not run, and not done.**

* **Checks on this request:** none reported, because the repository has no CI.
* **Cancelling the `merge master` overlap** is the human's. The answer to the plan's
  first question was yes, but the status is not mine to set.