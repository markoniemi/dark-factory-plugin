---
id: location-of-review
status: in_review
priority: high
kind: task
branch: task/location-of-review
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/2

- is location of ci, pr, sonar in scope of factory plugin? or is it in scope of task-plugin?

# Implementation Plan

The question already has an answer in the tree, and it is a bad one:
`pr_host_url` was added to **this** plugin's `userConfig` in 0.4.0, and finding 1
of `docs/SkillSize.md` shows it cannot work. `run-factory` says "when this skill
and the protocol disagree, the protocol wins", and the protocol opens requests
from `origin` without ever reading `pr_host_url` — so the key's one behaviour,
refusing a host that cannot be driven, is unreachable text. A setting landed in
the wrong plugin and died there. That is the whole case for settling the rule
before `CI/CD url` and `Sonar url` repeat it twice more.

## The rule

**A setting belongs to the plugin whose text acts on it.** Two tests, and they
agree on all three cases:

1. **Who acts on the value?** The one that reads it and does something is its
   owner. A key read by nobody is not configuration, it is documentation of an
   intention.
2. **Does it still make sense with `task` alone?** `dark-factory` depends on
   `task`; `task` must not know the factory exists. So a `task` key has to be
   worth setting by a human running `/task:task` by hand, with no factory
   anywhere.

Applied:

| Location | Owner | Why |
| :- | :- | :- |
| Pull request | `task` | The protocol already opens the request from `origin`, drives `gh`/`glab` and writes the `pr:` line. A human using `task` by hand whose `origin` is not the review host needs to say so. Both tests point upstream. |
| CI / CD | `dark-factory` | Nothing in the protocol reads a build result; it has no step where a verdict could land. The factory has one — the AI review, inside the transition into `in_review`, which is the only place in the system where a non-human opinion about a branch is gathered. |
| Sonar | `dark-factory` | Same as CI/CD: a verdict about a branch, consumed by the same phase. |

The split is not arbitrary. A pull request is **part of the state machine** —
reaching `in_review` creates it, and `approved` → `done` checks it merged. A CI
run and a Sonar scan are **opinions about a branch**, and gathering those before
a human sees it is what this plugin added that the protocol does not have.

## Steps

1. **Write the rule down once** — a `### Which plugin owns a setting` subsection
   in `docs/DarkFactory.md`, next to the configuration table: the two tests and
   the three-row table above. One place only: finding 6 of
   `docs/SkillSize.md` is that four rules live in five copies and one has already
   drifted, so this task does not also summarise itself in `README.md` or in
   either `SKILL.md`.
2. **Resolve `pr_host_url`**, which the rule says is in the wrong plugin and
   which finding 1 says does not work. Open question 1 picks which of three.
3. **Leave `CI/CD url` and `Sonar url` alone.** The rule tells them whose
   `userConfig` they extend, which is what unblocks them; editing another entry's
   text is a human's.
4. **No change to either skill** unless step 2's answer removes the dead
   `pr_host_url` text, in which case `run-factory`'s **Where a request lives**
   loses the two bullets finding 1 and finding 2 condemn, and
   `factory-status` loses its reference to the key.

## Verification

Markdown, and `plugin.json` only if step 2 removes a key. The rule is testable
against the four settings that already exist, which is the point of writing it as
a test rather than a list:

| Key | Who acts on it | Makes sense with `task` alone | Verdict |
| :- | :- | :- | :- |
| `max_tasks_per_run` | the pass | no — `task` has no pass | correctly here |
| `review_skill` | the AI review | no — `task` has no review phase | correctly here |
| `review_rounds` | the AI review | no | correctly here |
| `pr_host_url` | **nobody** | yes — a host override is useful by hand | **wrong plugin** |

The rule predicts the one key that is already broken and clears the three that
work, which is as much as a rule about where text lives can be verified. If
step 2 removes the key:

```
Get-Content plugins\dark-factory\.claude-plugin\plugin.json -Raw | ConvertFrom-Json |
  Select-Object -ExpandProperty userConfig | Get-Member -MemberType NoteProperty
```

three names, not four.

### answers, first round

Three questions, and the first one defeats part of the plan above.

**Does `task` need sonar and ci?** With `create_pull_request: true`, it needs
**no configuration at all**. The checks are attached to the request the protocol
already created, and the tool it already drives reads them:

```
gh pr checks <branch>          # glab ci status, on GitLab
```

Verified here: `gh pr checks 1` exits 1 with "no checks reported on the
'task/reduce-skill-size' branch", because this repository has no CI. The command
is right; there is nothing for it to report.

That removes the premise of the plan's test 2. I argued a human using `task` by
hand would not configure a CI URL, and concluded CI therefore belongs to the
factory. The real reason they would not configure one is better: **with a request
there is nothing to configure.** No URL, and no new secret either — `gh` and
`glab` already hold the credentials, which is the same reason
`pull-request url` could rule authentication out of scope.

So the location question splits on something the plan never mentioned:

| | Config needed | Auth needed | Who can read it |
| :- | :- | :- | :- |
| `create_pull_request: true` | none | none — `gh`/`glab` already authenticated | anything that can run `gh` |
| `create_pull_request: false` | URL per system | yes, a token the factory would hold | only something given that token |

The second row is the one `CI/CD url` and `Sonar url` were written for, and it is
the row that carries every hard question. The first row is nearly free.

**Who reads them, when, and what happens if they fail?** Timing is the whole
answer, and it is why a configuration table was the wrong shape to think in.
CI starts at the push and takes minutes; the protocol's `in_progress` →
`in_review` sequence pushes, opens the request, writes the `pr:` line and sets
the status without pausing. **At the moment `in_review` is set, the checks are
pending, not green and not red.** Nothing can read a verdict synchronously
without waiting for one.

Four readers, each at a different time:

| Who | When | What a failure does |
| :- | :- | :- |
| The factory, running tests locally | before the push, inside `planned` → `in_review` | stops the pass. Existing rule, no new config, no waiting |
| The factory, reading the request's checks | on a later pass, while the task sits at `in_review` | reported on that task's line. It **cannot** move the status: `in_review` → `changes_requested` is a human's |
| A human | at the `in_review` gate | sets `changes_requested`; the factory then fixes it. Existing path |
| The protocol, at `approved` → `done` | before deleting the branch | nothing new. The host gates its own merge, and merging is the human's |

Two consequences:

* **The cheap reader is the second row, and it is the same shape as finding 11**
  (`bug: merged but not approved is invisible`). Both are "a pass walks past an
  `in_review` task with a `pr:` line and never asks the host anything". One
  `gh pr view`/`gh pr checks` answers both. That argues the two tasks share an
  implementation even though they were entered separately.
* **A failing CI run is the same class of thing as a failing test**, and the
  protocol already stops a pass on a failing test. The difference is only where
  it ran. So CI that merely repeats what a local test run would have said is
  latency, not information: it earns its place for what cannot run locally —
  several platforms, integration environments, secret-bearing jobs — and Sonar
  earns its place by being a different analysis, not a slower test.

**Should we write use cases from both perspectives?** Yes, and for a reason
worth stating: every disagreement above is about **timing** — when the result
exists, and who is standing there when it does. A configuration table hides
timing, which is how `pr_host_url` shipped as a key nobody reads. A use case
cannot hide it.

So the rewritten plan should lead with timelines, not with ownership: one per row
of the reader table, for `create_pull_request` on and off, each saying what is
known at that instant and what the reader may do about it. Ownership then falls
out of the timelines instead of being argued from first principles.

**What this does to the plan above.** The rule — a setting belongs to the plugin
whose text acts on it — survives, and still condemns `pr_host_url`. What does not
survive is the three-row table that assigned CI and Sonar to this plugin: with a
request there is no setting to assign, and the question becomes who *reads* the
checks, which is a different question with a different answer. Open question 2
(gate or record) is answered for the with-request case: **record**, because the
status it would gate is a human's and the verdict arrives after the transition
has already happened.

It also casts doubt on `feature: review signals` as scoped. That entry treats CI,
Sonar and a second reviewer as one idea. But the AI review is synchronous, local
and inside a transition, while CI and Sonar are asynchronous, remote and arrive
after it. One abstraction over both would have to hide that difference, and the
table above says the difference is the design.

### answers, second round — the split, settled

`pr_host_url` belongs to `task`. CI and Sonar belong to `dark-factory`.

One correction to the unit: **"URL" is the wrong thing to own for CI and Sonar**,
because whether a URL exists at all depends on `create_pull_request`.

| | `create_pull_request: true` | `create_pull_request: false` |
| :- | :- | :- |
| CI / Sonar URL | **no key exists** — the checks hang off the request and `gh pr checks` reads them | one URL per system, plus a token → `dark-factory` |
| Who reads the result | `dark-factory` | `dark-factory` |

So two separable things, both landing here: **the key**, needed only in the right
column, and **the reading and reporting**, needed in both. Ownership of a key and
ownership of the reading can differ — `task` could read `gh pr checks` at
`approved` → `done` while owning no CI setting, because with a request there is
no setting to own. That is why the rewrite says "who reads what, when" and not
"who owns which key": a key-ownership table cannot express the left column, where
the useful answer is "no key, and the factory still does the reading".

This settles two of the three open questions below:

* **Question 1 — `pr_host_url`:** the first option. Delete it from
  `plugins/dark-factory/.claude-plugin/plugin.json`, cut the dead refusal and
  tracking text from `run-factory` (findings 1 and 2 of `docs/SkillSize.md`) and
  the reference from `factory-status`. A `task` entry for a real host override is
  a human's to enter upstream; nothing here opens one.
* **Question 2 — gate or record:** record. The status a CI failure would gate is
  a human's, and the verdict arrives after the transition that would have been
  gated has already happened.

Question 3 — whether this comes before `feature: review signals` or replaces it —
stays open, and the first round's doubt about that entry's scope stands.

## Open questions

1. **What happens to `pr_host_url`?** It shipped in 0.4.0 and does nothing.
   Three ways:
   * **Delete it** from `plugins/dark-factory/.claude-plugin/plugin.json` and
     cut the dead text from both skills. Honest, and the rule's own answer.
     Needs an entry in the `task` repository for a real host override, which is
     a human's to enter.
   * **Keep it as tracking only**, deleting just the refusal bullet that cannot
     run. Leaves a key whose whole job is to be quoted in a report.
   * **Leave it** and treat finding 1 as acceptable. Then the rule is written
     down and immediately contradicted by the tree.

   Proposed: delete it. A key nothing reads is the thing the rule exists to
   prevent.
2. **Gate, or record?** If a red CI run must block `approved`, that is a change
   to a transition, transitions are the protocol's, and the CI setting moves
   upstream with the gate. This plan assumes **record only**, which keeps CI and
   Sonar here. That is the same question `feature: review signals` lists
   unanswered, and the location cannot be final until it is answered.
3. **Does this task come before `feature: review signals`, or replace it?**
   Proposed: before. This one settles whose configuration file the signals live
   in; `review signals` then designs their schema inside it, with one of its two
   questions already answered and only auth left. A schema designed before its
   home is known gets redesigned. If instead the two should be one task, this
   entry's content folds into that one and this file goes `cancelled`.

Questions 1 and 2 were answered in the second round above and are implemented.
Question 3 is still open and was deliberately not decided here: it is about which
*entry* does the next piece of work, and entering or folding a backlog entry is a
human's.

## AI review

* Round 1 — reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...task/location-of-review`. 0 findings: "Docs/config-only
  change; no runtime logic in the diff." Nothing fixed, nothing left out of
  scope. No second round, because there were no fixes to re-review.

## How to review

One commit on `task/location-of-review`, five files. The change deletes a
setting, deletes the text that could never run, and writes one rule in one place.

1. **See the shape of it.**

   ```
   git diff main...task/location-of-review --stat
   ```

   Five files, 67 insertions, 44 deletions: `plugin.json`, both `SKILL.md`,
   `docs/DarkFactory.md`, `README.md`.

2. **The key is gone and the manifest still parses.** Run on the branch:

   ```
   git show task/location-of-review:plugins/dark-factory/.claude-plugin/plugin.json |
     ConvertFrom-Json | Select-Object -ExpandProperty userConfig |
     Get-Member -MemberType NoteProperty | Select-Object -ExpandProperty Name
   ```

   Three names — `max_tasks_per_run`, `review_rounds`, `review_skill` — where
   there were four.

3. **Nothing live still refers to it.** Every remaining mention of `pr_host_url`
   is a record, not an instruction: two in `docs/DarkFactory.md` that say the
   option existed in 0.4.0 and was removed in 0.5.0, and the rest in
   `docs/SkillSize.md` and three task files, which are history.

   ```
   git grep -n pr_host_url task/location-of-review -- README.md docs plugins
   ```

4. **The cut.** `git diff main...task/location-of-review -- plugins/dark-factory/skills/run-factory/SKILL.md`
   — **Where a request lives** goes from 23 lines to 5. Check that what is left
   still says the protocol opens the request and the factory does not, and that
   nothing instructs the factory to refuse by name or to quote a configured host.
   The `## Report` and `factory-status` lines lose "or from `pr_host_url`" and
   keep "never constructed from the remote".

5. **The rule.** `git diff main...task/location-of-review -- docs/DarkFactory.md`
   — the new `### Which plugin owns a setting`: two tests, a table applying them
   to the four settings that existed, the CI/Sonar two-column table, and the
   record-not-gate paragraph. It is written **only** there — not in either skill
   and not in `README.md` — because finding 6 of `docs/SkillSize.md` is that four
   rules live in five copies. Check that claim holds: `README.md` loses a clause
   and gains nothing.

6. **Judge the rule by its own table.** It clears `max_tasks_per_run`,
   `review_skill` and `review_rounds`, and condemns `pr_host_url`. If you
   disagree with the rule, that row is where to argue: it is the only evidence
   offered that the rule predicts anything.

**Not run, and not done.**

* Nothing exercises a pull request host here, and nothing needs to: the change
  removes a setting rather than adding behaviour. The `pr:` line, the report URL
  and `factory-status` are untouched and were proved working by request #1.
* No entry was opened in the `task` repository for the host override the rule
  says belongs upstream. Entering work there is a human's.
* CI and Sonar are only *assigned* here, not implemented. `CI/CD url` and
  `Sonar url` remain their own entries, now knowing whose configuration they
  extend and that a request-carried check needs no configuration at all.
* `docs/SkillSize.md` is deliberately left alone although findings 1, 2 and 9 are
  now fixed. It is a dated snapshot of commit `8ed9eb0` and says so in its first
  line; editing it would make it a worse record, not a better one.
* Your own settings never set `pr_host_url`, so no dead value is left behind in
  `~/.claude/settings.json`. The one dead option there is still `require_sandbox`,
  which is finding 10 and outside this repository.
