---
id: merged-but-not-approved-is-invisible
status: in_review
priority: medium
kind: bug
branch: bug/merged-but-not-approved-is-invisible
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/3

Finding 11, found while landing `reduce skill size` and not in that task's
report, which was already merged. A human merged request #1 on the host before
setting `approved`, and nothing noticed: the work was on `main`, the task file
still said `in_review`, and the branch still existed locally and on `origin`.

Why it matters. The task can sit at `in_review` for good. `factory-status` keeps
printing it under **Waiting on a human** with no hint that the merge already
happened, so the one gate left looks like real work instead of a formality. The
branch is never cleaned up either, because `approved` → `done` is what deletes
it. An unattended factory then reports a human gate that a human believes they
already cleared.

The cheap half. `factory-status` already reads the task file's `pr:` line, so
one `gh pr view <branch> --json state` per `in_review` task with a request turns
"waiting on you" into "merged, set `approved`". That stays read-only and changes
no status.

Two questions the plan must answer:

- **Report, or act?** Setting `approved` is a human's, so reporting is the
  conservative answer — but then the branch cleanup waits on a human too, and
  the whole point of `approved` → `done` was that the factory does it. Decide
  whether a merged request lets a pass skip the gate, or only say the gate is
  stale.
- **Whose rule is it?** This plugin's `factory-status`, or upstream in `task`,
  which owns `approved` → `done` and the host reference the check would use.
  Same split the clean-tree task hit.

Out of scope: merging anything. The factory never merges a request, and nothing
here changes that.

# Implementation Plan

## The real bug is more general than the symptom

The entry describes one case. The mechanism behind it is one sentence: **nothing
ever asks the host about a task sitting at `in_review`.** A pass walks past such
a task, prints it under **Waiting on a human**, and never looks at the request
whose URL is already in the task file.

Three things are invisible for that one reason, and the merge is only the first:

1. The request is **already merged**, so the gate a human is being asked to clear
   is one they believe they cleared. This is finding 11.
2. The request's **checks are red or green**, which `location of review` settled
   is this plugin's to read — and with `create_pull_request` on it needs no
   configuration, because the checks hang off the request and `gh pr checks`
   reads them with credentials `gh` already holds.
3. The request was **closed without merging**, which means the work was rejected
   on the host while the task file still says a human is thinking about it.

So the fix is one step in both skills — *ask the host about an `in_review` task's
request* — and this task implements it for case 1, in a shape that case 2 can
extend without redesign. It does not implement case 2; `CI/CD url` and
`Sonar url` own that.

## Answering the entry's two questions

**Report, not act.** The tempting argument for acting is that merging is itself a
deliberate human act, and a stronger one than typing `approved`: a human who
merged has accepted the work *and* landed it. The argument fails on **who**. A
merge can come from anyone with write access, from an auto-merge rule configured
months earlier, from a bot, or from another agent. The protocol's `approved`
means *the human who owns this backlog accepted this work*. Inferring it from a
merge imports the host's permission model into the backlog's gate, and the
factory would then be able to pass a human gate by reading a remote.

So a merged request makes the factory **say so, loudly**, and nothing else. The
branch cleanup stays in `approved` → `done` where it is: deleting it early would
leave that transition with nothing to delete and would spread one job over two
places.

**Whose rule is it? This plugin's** — and the rule `location of review` just
wrote decides it rather than being argued afresh. A setting, or a behaviour,
belongs to the plugin whose text acts on it:

* The **reading and reporting** happens in `factory-status`'s output and in a
  pass report. Both are this plugin's; `task` has neither.
* No **protocol rule changes**, because the answer is "report". Had the answer
  been "act", a transition would have changed and the work would have moved
  upstream to `task`. The two questions were coupled all along: report ⇒ here,
  act ⇒ upstream.
* `task` keeps its own host query at `approved` → `done`, which is unaffected.

## Steps

1. **State the reading once, in `docs/DarkFactory.md`** — a short subsection next
   to `### Which plugin owns a setting`: a task at `in_review` whose task file
   has a `pr:` line gets one host query per pass, what is asked, what is done
   with each answer, and that a failed query changes nothing. One home, because
   both skills need it and finding 6 of `docs/SkillSize.md` is that four rules
   live in five copies.
2. **`factory-status`** — in the **Waiting on a human** group, an `in_review`
   task with a `pr:` line appends the request's state:
   * merged → `— merged, set approved` (the loud case: the gate is stale)
   * closed unmerged → `— closed without merging`
   * open → unchanged from today, because "open" is what the line already means
   The skill stays read-only: it writes no file and sets no status.
3. **`run-factory` `## Report`** — the line listing tasks waiting on a human
   carries the same suffix, so a cron log or a `/loop` transcript shows a stale
   gate without anybody opening `factory-status`.
4. **Query by the URL, not the branch.** `gh pr view <url> --json state` takes
   the `pr:` line verbatim. The entry above proposes `gh pr view <branch>`, which
   needs a branch that may already be deleted — and both skills already say never
   to construct a URL, so using the one the host wrote is the consistent choice.
   The GitLab equivalent is `glab mr view <url> --output json`, and which tool to
   use follows the protocol's host reference, not a new rule here.
5. **Degrade, never stop.** `gh` missing, unauthenticated, rate-limited or
   offline → print today's line unchanged and say once in the report that the
   host could not be reached. A pass never stops on it: an unreachable host is
   not a failing test, and `factory-status` must keep working offline.

## Verification

Markdown only, so nothing to unit test. The host queries are real and can be run
by hand:

```
gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/1 --json state
gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/2 --json state
```

Both print `MERGED`, so the merged branch of the logic has real data from the two
requests this repository has. The **open** case is proved by this task's own
request while it is at `in_review`, and the **closed unmerged** case has no
example here and will be stated as untested rather than claimed.

The degradation path is testable without breaking anything:

```
$env:PATH = "C:\Windows\System32"; gh pr view 1 --json state
```

`gh` not found → the skills must print today's output, not stop.

## Open questions

1. **Is report-only right?** The plan argues yes, on the grounds that a merge
   can come from anyone with write access while `approved` means the backlog's
   owner accepted it. The alternative — a merged request lets a pass run
   `approved` → `done` itself — removes a real annoyance and would have saved
   two manual steps today. It is also a change to the protocol, so it moves to
   `task` if you want it.
2. **May `factory-status` depend on the network?** It is advertised read-only
   and is currently entirely offline: it reads files. After this it reads files
   and asks a host. Still read-only, never writing, and degrading when the host
   is unreachable — but a human running it on a plane now sees a slower, quieter
   version. Accept, or confine the host query to `run-factory` and leave
   `factory-status` offline?
3. **Does this task read the checks too?** `location of review` settled that CI
   and Sonar reading belongs here and needs no configuration when a request
   carries them, and this is the step where it would happen. The plan says no:
   one step, one case, and `CI/CD url` and `Sonar url` extend it. Say so if you
   would rather have it all at once, since the step is being written either way.

### answers

1. if branch is merged, does task need to go to approved, it could go directly to done.
2. an edge case, show what is available offline
3. not yet

Answers 2 and 3 were implemented as given: the host query degrades to whatever
is available without it, and the request's checks are not read.

**Answer 1 was not implemented, and could not be here.** It is a fair question
and the plan said so, but there is no `in_review` → `done` route in the protocol.
Adding one is a new transition, transitions belong to `task`, and a rule written
only in this plugin would be unreachable text, because `run-factory` hands every
disagreement back to the protocol — which is exactly how `pr_host_url` died four
commits ago. Writing it here would have recreated finding 1 of
`docs/SkillSize.md` on purpose.

So the answer is recorded as the decision it is, and what this task built is the
half that belongs here: the factory reports the stale gate. Making it skip the
gate needs an entry in the `task` repository, which is a human's to enter. One
option for that entry, if you want it: `approved` → `done` already queries the
host, so the upstream change is a route from `in_review` to `done` taken only
when the request is merged — not a redefinition of `approved`.

## AI review

* Round 1 — reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...bug/merged-but-not-approved-is-invisible`. 0 findings:
  "Docs/markdown-only diff; no runtime code changed." Nothing fixed, nothing
  left out of scope. No second round, because there were no fixes to re-review.

## How to review

One commit on `bug/merged-but-not-approved-is-invisible`, four files. Both skills
gain one host query; nothing else changes.

1. **See the shape of it.**

   ```
   git diff --stat main...bug/merged-but-not-approved-is-invisible
   ```

   Four files, 75 insertions, 1 deletion: `docs/DarkFactory.md`, both
   `SKILL.md`, and the version in `plugin.json`.

2. **The query works by URL, which is what the skills now instruct.** Run:

   ```
   gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/1 --json state
   gh pr view https://github.com/markoniemi/dark-factory-plugin/pull/2 --json state
   ```

   Both print `{"state":"MERGED"}`. Ran. The plan originally proposed
   `gh pr view <branch>`, taken from the entry; the branch of #1 is gone and #2's
   was squash-merged, so the URL is the only handle that survives — and both
   skills already say never to construct one.

3. **The degradation path, ran:**

   ```
   $env:PATH = "C:\Windows\System32"; gh pr view <url> --json state
   ```

   `gh : The term 'gh' is not recognized...`. That is the case both skills must
   absorb: print every line they printed before, say once that request states are
   unknown, and never stop the pass.

4. **`factory-status`** — `git diff main...bug/merged-but-not-approved-is-invisible -- plugins/dark-factory/skills/factory-status/SKILL.md`.
   A five-row table of what each answer appends. Check the skill is still
   read-only: it must write no file and set no status.

   **This went beyond the plan**, which said `in_review` only. The query also
   covers `approved`, because the **Waiting on a human** group has always
   promised to name "an `approved` task whose request is open but not merged" and
   nothing read the host, so that promise could not be kept. One query makes
   existing text honest. If you would rather keep strictly to the plan, that is
   two table rows to delete.

5. **`run-factory`** — the `## Report` addition: the waiting-on-a-human line
   carries the same suffix, and a paragraph saying plainly that a merged request
   does **not** let the pass skip the gate.

6. **`docs/DarkFactory.md`** — `### Asking the host about an open review`: the
   mechanism, the report-not-act argument, where answer 1 lands, and the
   degradation rule. One home, as `### Which plugin owns a setting` next to it
   established, so neither skill repeats the reasoning.

7. **Version 0.6.0.** Both skills changed behaviour; a cache entry holding one
   version with two behaviours is finding 8.

**Not run, and not done.**

* **`closed without merging` has no example here.** This repository has two
  requests and both merged, so that row of the table is untested. Stated rather
  than claimed.
* **The `open` row is testable on this task's own request** while it sits at
  `in_review`: `/dark-factory:factory-status` should print this task with its URL
  and no suffix, because "open" is what the line already means.
* **No checks are read** (answer 3). `CI/CD url` and `Sonar url` extend this same
  step, which is why it is one query with the answer appended rather than a
  merge-specific branch.
* **No entry opened upstream** for answer 1. Entering work in the `task`
  repository is a human's.
* **The branch cleanup is untouched.** It stays in `approved` → `done`; deleting
  a branch when the merge is noticed would spread one job over two places and
  leave that transition with nothing to delete.
