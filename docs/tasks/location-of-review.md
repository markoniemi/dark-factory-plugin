---
id: location-of-review
status: plan_review
priority: high
kind: task
branch: task/location-of-review
---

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
