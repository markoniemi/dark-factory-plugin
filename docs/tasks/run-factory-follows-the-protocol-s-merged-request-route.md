---
id: run-factory-follows-the-protocol-s-merged-request-route
status: in_progress
priority: medium
kind: task
branch: task/run-factory-follows-the-protocol-s-merged-request-route
---

`run-factory` has no `in_review` row in its transition table, so a pass never acts on
a merged request even when the protocol gives the route. Once the protocol says a merged
request goes to `done`, the factory takes that route, and nothing else from `in_review`:
`approved` and `changes_requested` stay the human's.

The skill text, `docs/DarkFactory.md`, and the `What the factory never does` list all
say a human sets `approved` and the factory lands it, which is the pre-0.18.0 rule.
Dark-factory adds no rules of its own, so it follows the protocol. Update these
together, and only after the protocol version that has the route is the enabled one.

# Implementation Plan

## The rule to follow is the protocol's, so the factory must not restate it

Protocol 0.18.0, `in_review` → `approved`: with `create_pull_request` on, the host
records the human's decision. A merged request goes to `done` through the agent. A
rejected request goes to `changes_requested`. The agent never writes `approved`.

Protocol 0.15.0, the version enabled on this machine at user scope, has none of this.
It says a human sets `approved`, and the agent lands it.

The factory therefore cannot write the rule into its own text. Written as "a merged
request goes to `done`", it would be right for 0.18.0 and wrong for 0.15.0, and the
factory cannot tell which one it is running. This is the same failure as `pr_host_url`:
text that says what the protocol does, and drifts when the protocol changes.

## The step: defer to the protocol at the moment of the transition

The `run-factory` table gains one row, written as a pointer, not a rule:

| Status | Action |
| :- | :- |
| `in_review` with a merged request | follow `/task:task` for the transition the protocol gives from here, if it gives one; otherwise nothing |

The row says what to look at, and the protocol says what happens. On 0.15.0 the
protocol gives no transition from `in_review`, so the row does nothing and the pass
reports the task as waiting, as it does now. On 0.18.0 the protocol gives `done`, and
the pass takes it. Neither case needs the factory to know the version.

The "never does" list keeps `in_review` → `approved` and `in_review` → `changes_requested`
as the human's, and adds one line: the factory takes `in_review` → `done` only on a merged
request, and only as the protocol gives it.

## What the pass needs before it can act

A merged request is only known if the pass asks the host. That is the query in
`in-review-tasks-report-their-request-s-state`, which this task depends on. Without it
the row above has nothing to match. So this task is planned after that one, and
implemented after it too.

## Steps

1. **`run-factory` `## What the factory may do`** — add the row above, as a pointer.
2. **`run-factory` `## What the factory never does`** — the one line about `done`, and
   no other change, so `approved` and `changes_requested` keep their wording.
3. **`docs/DarkFactory.md`** — the sections that say a human sets `approved` and the
   factory lands it. Change them to say the host's merge is the human's approval on
   protocol 0.18.0, and that on 0.15.0 the old rule holds. Naming both versions is the
   one place the docs state a version, because the change is the version.
4. **`docs/DarkFactory.md` `### Which plugin owns a setting`** — no change. The route
   is the protocol's, so the rule already points there.

## Verification

Testable only after the protocol this task depends on is enabled, so the plan can
state what each version must show:

- **On 0.15.0 (today).** A pass over `review signals`, which is `in_review` with
  PR #4 merged, must change nothing and say the task waits at `in_review`. Running it
  now is the check. It must not move the task to `done`.
- **On 0.18.0.** The same pass must move `review signals` to `done`, delete the local
  branch `feature/review-signals`, and write the status on `main`. This is the case
  the entry exists for, and it cannot be run until the enabled version changes.

Neither is run yet. The first is cheap and should be run when the in-review query
lands. The second waits on `/plugin`.

## Open questions

1. **Is a pointer row enough?** The row defers everything to the protocol. The
   alternative, writing the rule, is what the plan rejects. Confirm the pointer, or say
   which part of the route the factory should own instead of the protocol.
2. **Should the docs name two versions?** Step 3 names 0.15.0 and 0.18.0 in
   `DarkFactory.md`. It is the only honest way to write a change that depends on the
   version, but it dates the text. Confirm, or leave the docs saying "the protocol's
   rule" with no version.
3. **Does a `done` through the agent delete the branch?** The 0.18.0 protocol's
   `landing.md` is the authority, and this plan has not read it. Read it before step 1
   is implemented, so the factory does not delete a branch the protocol would keep.

### answers

1. confirm
2. host merge is the humans approval
3. yes