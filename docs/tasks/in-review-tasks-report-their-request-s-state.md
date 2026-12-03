---
id: in-review-tasks-report-their-request-s-state
status: in_review
priority: medium
kind: task
branch: task/in-review-tasks-report-their-request-s-state
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/6

Each pass reads the request of every `in_review` task that has a `pr:` line, and
reports its state on that task's line: merged, closed without merging, conflicting
with `main`, or checks failing. Reporting only. A merged request does not set
`approved`, and a conflict is not fixed here.

A `cancelled` task that still has an open request is reported as an open request
that is no longer valid, so a human can close it. The factory does not close it.

This widens the query step of `bug: merged but not approved is invisible`, which was
cancelled. The conflict case is the `merge master` problem: merging a clean base is
the factory's, and a conflict goes to a human.

Protocol 0.18.0 changes the rule. With `create_pull_request` on, the merge is the
human's approval: the host records it, a merged request goes to `done` through the
agent, a rejected one to `changes_requested`, and the agent never writes `approved`.
The installed task-plugin on this machine is 0.15.0, which has no such route, so this
task is written against 0.18.0 and must not assume the enabled version.

# Implementation Plan

## What is asked, and what is already on disk

The entry asks for one thing: every `in_review` task with a `pr:` line says where its
request stands, on every pass, without anyone opening GitHub. Most of the query is
already written. `run-factory` reads checks through `gh pr checks <url>` in the check
loop, and `factory-status` appends a checks verdict. This task adds the request's
**state** and the **mergeability**, and reuses the same single query per task.

## The one query

```
gh pr view <url> --json state,mergeable,mergeStateStatus
```

The URL comes from the `pr:` line, never from the branch name. A branch can be
deleted once its request merges, so the URL is the only handle that survives. The
same rule that `review signals` set for checks applies here.

## What each answer prints

| Request | Line says |
| :- | :- |
| `MERGED` | ` — merged on the host` |
| `CLOSED` | ` — closed without merging` |
| `OPEN`, `mergeable` = `CONFLICTING` | ` — conflicting with main` |
| `OPEN`, `mergeable` = `MERGEABLE` | nothing: an open, clean request is what the line already means |
| `OPEN`, `mergeable` = `UNKNOWN` | ` — mergeability not computed yet` |

Checks keep their verdict from the check loop, so a line can carry both:
` — conflicting with main, checks failing: <names>`.

The merged line says **merged on the host**, and it stops there. It does not say what
the protocol does next. That is the factory's rule written in the protocol, and the
protocol changed between 0.15.0 and 0.18.0. A reporting line that states the rule
would go stale the same way `pr_host_url`'s text did. What the pass then does belongs
to `run-factory follows the protocol's merged-request route`.

## A cancelled task with an open request

A `cancelled` task is skipped for transitions, but it is not skipped for this query.
If its `pr:` line names a request that is still `OPEN`, the report says so:

```
<id> [cancelled] — open request, no longer valid: <url>
```

The factory never closes it. Closing a request is the human's, and a closed request
is the only clean outcome; the report only makes sure someone knows it is still open.

## Degradation

A host that cannot be reached, or `gh` missing or unauthenticated, changes nothing:
the line prints as it does today, one note in the report says the host could not be
asked, and the pass goes on. This is the rule the check loop already sets. An
unreachable host is not a failing test.

## Verification

Real data is on the host now, and it covers the cases that matter:

```
gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/4 --json state,mergeable,mergeStateStatus
gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/5 --json state,mergeable,mergeStateStatus
gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/3 --json state,mergeable,mergeStateStatus
```

- #4 is `MERGED`. `review signals` is `in_review` with that URL, so its line must read
  `merged on the host`. This is the case that started the task.
- #3 is `MERGED` and belongs to `bug: merged but not approved is invisible`, which is
  `cancelled`. A merged request on a cancelled task is not an open request, so its
  line must say nothing about being open.
- The **open and conflicting** case has no example on the host now, and will be stated
  as untested rather than claimed.
- The degradation case: `$env:PATH = "C:\Windows\System32"; gh pr view <url>`. `gh`
  not found, and the pass prints today's lines and one note.

## Open questions

1. **Is `mergeable` reliable right after a push?** GitHub computes it lazily, so a
   fresh request can read `UNKNOWN` for a while. The plan prints that honestly rather
   than retrying. Confirm, or should the check loop wait for it?
2. **Should `factory-status` ask the host too?** It was read-only and offline before.
   The earlier plan said yes, for the `approved` and `in_review` lines. Confirm, since
   this makes the status view depend on the network.
3. **Does a cancelled task with an open request get any other report?** The plan says
   only the line. A human who reads `factory-status` will see it; nothing else needs it.

### answers

1. if factory polls in_review tasks on every run, it doesnt matter
2. yes, when possible
3. locally cancelled with open pull request could delete pr

## AI review

* Round 1 — reviewer: `/code-review` (built-in, the `auto` choice), run at `low` on
  `main...task/in-review-tasks-report-their-request-s-state`. 2 findings, both real.
  An important one: the cancelled-task query was scoped to `in_review` only, so a
  cancelled task was never asked about and its open-request line could not print.
  A nit: the query count was not stated, and it is two calls for `in_review`. Both
  fixed in `889d82f`: the query now covers `in_review` and `cancelled`, and the
  count is written down in all three texts.
* Round 2 — `/code-review` (`low`) on `889d82f` only. 2 nits, both wording, and both
  left open. The rounds are used up, so per the protocol they are recorded here for
  the gate, not fixed without a review:
  1. The cancelled line's format is not spelled out in the `factory-status` table,
     so a status view and a pass report could print it differently. The text says
     only that the state and checks "share the `in_review` line".
  2. One sentence in `run-factory`'s report section covers `cancelled` only by
     implication, and its line is hard to read.

## How to review

The work is on `task/in-review-tasks-report-their-request-s-state`, pull request #6:
three commits, the code (`132b47f`) and the round 1 fixes (`889d82f`). It changes
the factory's text and the manifest, not the protocol. Version 0.7.0.

1. See the shape of it:

   ```
   git diff --stat main...task/in-review-tasks-report-their-request-s-state
   ```

   Four files: `docs/DarkFactory.md`, `plugin.json`, both skill `SKILL.md` files.

2. The query works on the two merged requests this repository has. Run:

   ```
   gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/4 --json state,mergeable
   gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/3 --json state,mergeable
   ```

   Both print `"state":"MERGED"`. Ran. For #4 the line reads ` — merged on the host`. For
   #3, a cancelled task, the line says nothing about being open.

3. The degradation path, ran:

   ```
   $env:PATH = "C:\Windows\System32"; gh pr view 4 --json state,mergeable
   ```

   `gh` is not recognized, so the pass prints today's lines and one note. Restore the
   shell's `PATH` afterwards.

**Not run, and not done.**

* **The open rows of the table have no example.** No request on this host is open and
  clean, or open and conflicting, so the `CONFLICTING` and `MERGEABLE` lines are
  untested. They are stated, not claimed.
* **`mergeable` can read `UNKNOWN` right after a push.** The line says so, which is the
  plan's answer to question 1. Not retried.
* **Answer 3 is not implemented as written.** "Could delete pr" would make the factory
  close a request. The factory never closes one, and the protocol has no rule for it,
  so the report only says the request is still open. Closing it stays with a human.
* **The two open nits from round 2** are recorded above and left for the gate.
* **Checks on this request:** none reported, because the repository has no CI. Read
  with `gh pr checks`, and the empty answer is the only one this repository can give.