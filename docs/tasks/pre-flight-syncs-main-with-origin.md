---
id: pre-flight-syncs-main-with-origin
status: plan_review
priority: medium
kind: task
branch: task/pre-flight-syncs-main-with-origin
---

The pass reads local `main`, and nothing fetches. The host's copy can be ahead: two
PRs merged on it while local `main` stayed where it was, so a pass reported a
merged request as still waiting. Local `main` can also be ahead of origin with state
commits nothing pushed, so the backlog on the host and the one the factory reads drift
apart on every pass.

The pre-flight should fetch first. If local `main` is only behind, fast-forward it. If
it has diverged, stop and report, naming the unpushed commits. Never merge or rebase
unattended, since local `main` holds the status history. Whether `main` gets pushed is
the human's call, so this task only reports it.

# Implementation Plan

## The state of the world, measured

Taken on the day this plan was written, not assumed:

```
git rev-list --left-right --count main...origin/main   →   9  3
```

Local `main` has 9 commits the host lacks, and the host has 3 commits local lacks. The
three are `f25cc58` (PR #3), its revert `77049b6` (PR #5), and `c73d2f7` (PR #4). Both
sides hold real history, so neither can simply win. This is exactly the case the rule
below must stop on, and it is the test.

## The rule

Run in `run-factory` `## Before anything`, after the clean-tree check and before
anything reads the backlog. Counts come from `git rev-list --left-right --count main...origin/main`:

| Ahead | Behind | Action |
| :- | :- | :- |
| 0 | 0 | nothing to do |
| 0 | n | `git merge --ff-only origin/main`. Fast-forward only. If it fails, stop and report |
| n | 0 | continue, and report once that n commits are not pushed |
| n | m | **diverged. Stop the pass.** Name the unpushed commits and the host's commits |

The diverged row stops the whole pass, a named run included. Reading the backlog
from a diverged `main` would plan work from a state that neither copy has.

A fast-forward is the only write the rule may make. A merge, a rebase, a reset and a
push are all out. Pushing `main` is the human's call, so the report names the
unpushed commits and the human pushes them.

## Where a fetch can fail

`git fetch` needs the network. Offline, the counts cannot be read, so the rule
cannot be applied. The plan says: report that the host could not be asked, and
continue on local `main`, because the pass otherwise works offline and offline use is
the normal case for `factory-status`. The report says the sync was skipped, so a
human reading the log knows the state may be stale.

This is the one place the plan chooses to continue past an unknown, and it is an open
question below rather than a settled answer.

## Steps

1. **`run-factory` `## Before anything`** — add step 1a after the clean tree: fetch,
   apply the table, stop or report.
2. **Report line** — the sync's outcome is one line in the report: `main: in sync`,
   `main: fast-forwarded to origin (<n> commits)`, `main: <n> commits not pushed`,
   `main: diverged — stopped`, or `main: host not checked`.
3. **`docs/DarkFactory.md`** — one paragraph in `### Where task state lives`, saying
   that the pass fetches and fast-forwards, never merges, and that a push is the
   human's.

## Verification

The diverged case is testable right now, and it is the one that matters:

```
git fetch origin
git rev-list --left-right --count main...origin/main
```

Expected output is `9	3`. A pass with this rule must stop at the diverged row and
name the nine local commits and the three host commits, and change nothing.

The fast-forward case needs a state where local `main` is only behind. That state
does not exist in this repository today, so it is tested on a throwaway clone: clone
the repo, reset the clone's `main` back two commits, and run the rule. Expected: a
fast-forward, and the report line says so.

The offline case: disable the network for one fetch, or set an unreachable remote on
a clone. Expected: `main: host not checked`, and the pass continues.

## Open questions

1. **Offline: continue or stop?** The plan continues, since offline use is normal and
   the rule's job is to notice drift, not to block work. A human who wants strictness
   can say so, and it is a one-line change to the table. Confirm.
2. **Should a named run also fetch?** The plan says yes, because a named run on a
   stale `main` is no better than a full pass on one. Confirm.
3. **Is "continue past n unpushed commits" right?** The plan lets a pass run with local
   commits unpushed, because the status history must keep moving. The alternative stops
   every pass until a human pushes, which makes the factory wait on a push nobody asked
   for. Confirm.

### answers

1. yes
2. yes
3. yes