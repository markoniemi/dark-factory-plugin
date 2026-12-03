---
id: merge-master
status: plan_review
priority: medium
kind: task
branch: task/merge-master
---

When the factory is running, it may be necessary to merge from master before the review. This could be a config.

# Implementation Plan

## The question, and what it actually asks

The entry asks two things: **when** the factory should bring the branch up to date
with `main`, and **whether** that is a setting. The first decides the design; the
second follows from it.

## The problem is structural, not occasional

With `commit_state_changes` on, every status change is a commit on `main`. So `main`
moves on every pass, and a task branch cut before a pass is behind `main` by the
time its review runs. This is the normal state, and this repository has already hit
it: PR #4 was cut from `main`, and `origin/main` then gained a commit that touches the
same four files, so the request conflicted.

The consequence matters more than the conflict. The AI review reads `main...<branch>`
and the checks run on the branch alone. So a clean review and green checks can
describe code that will not be what lands.

## Decision

**Merge `main` into the branch before the AI review, when `main` has moved since the
branch was cut.** Not rebase: a rebase rewrites a branch that may already be pushed,
and the protocol forbids rewriting history. A merge keeps every commit.

The place is the first step of the route into `in_review`, before the AI review, so
the review and the check loop both see the code the merge produces.

## Not a setting

I propose it is not a config:

* The behaviour is what makes the review honest. Turning it off would mean reviewing
  code that will not land.
* A setting would invite the mistake `pr_host_url` made: a key read in one place and
  not the other.

If a real project needs a different behaviour, the answer is a frontmatter key in
`Tasks.md`, per the protocol's **Configuration**. This plan adds none.

## Steps

1. **`run-factory` `## The AI review`** — a new first step, before the reviewer is
   picked: if `main` is not an ancestor of the branch
   (`git merge-base --is-ancestor main <branch>` fails), run `git merge main` on the
   branch and commit the merge there. If it is an ancestor, do nothing.
2. **A conflict stops the pass.** `git merge --abort`, leave the task where it is,
   and name the conflicting files. The factory does not resolve a conflict by guessing;
   the protocol's git-error rule already covers this.
3. **Record it.** One line in `## AI review`: `base: main moved, merged <sha>`, or
   `base: up to date`. The line exists whenever the phase runs.
4. **No branch, no merge.** With `create_branch` off the work is already on `main`.
5. **Document it once**, in `docs/DarkFactory.md` `## The AI review`, one paragraph.

## Verification

Testable here, and the evidence already exists:

```
git merge-base --is-ancestor main feature/review-signals
```

Exits 1 while `main` has commits the branch lacks, which is the stale base in the
wild. A throwaway branch proves the merge path: cut it, add a commit on `main`, run
the step, and confirm both the clean merge and the `--abort` on a conflicting pair.

## Open questions

1. **Merge only when `main` moved, or always?** The plan says only when it moved: an
   always-merge adds a merge commit to every task with no information in it. Confirm.
2. **Should a conflict stop the pass or only the task?** The plan says the pass, since
   a git error already stops it. Confirm.
3. **Does the protocol need to say the base moves?** **Lazy branches** says nothing
   about a branch's base. If `task` should own the rule, that is an upstream entry, and
   a human enters it.
