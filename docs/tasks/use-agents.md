---
id: use-agents
status: plan_review
priority: low
kind: task
branch: task/use-agents
---

- factory will probably use agents. Should there be a config for using agents? Or should that config be in task-plugin?

# Implementation Plan

## Two questions, and the second is answered by the first

The entry asks whether the factory should use agents, and whether a switch for it
belongs here or in `task`. The second only has an answer once the first says where
agents would be used, so the plan takes the uses one at a time.

## Where an agent could run

| Phase | Agent fits? | Why |
| :- | :- | :- |
| Implementing code on the branch | No, not now | A subagent writes commits the pass did not make and cannot check. The factory's own test run and AI review would then be reviewing another agent's work through a summary. Sequential work gains nothing from it. |
| The AI review, several reviewers | Possibly | The reviewers are read-only on one diff and independent, so they can run side by side. |
| Waiting on checks | No | A poll loop with a sleep does the job. An agent adds a model call per poll for nothing. |

So the only use that could pay is parallel reviewers. The `review signals` plan left
this open as question 3, and this entry is where it gets answered.

## Decision

**No agents now. Reviewers run one after another.** The reason is measured, not
assumed. In this repository the two reviews already run take roughly 12 to 22 seconds
each. Running two in parallel saves about one of those, which is worth less than the
plumbing that parallel runs need: collecting several results, and attributing each
finding to the reviewer that produced it. The `review signals` list is already a
sequence, and changing it later is a few lines of skill text.

## Not a setting, either

Asked as a config, this has no answer yet. A key for a speed-up nobody has measured
is the mistake `pr_host_url` made. Once there is a measured case, the decision belongs
to the factory, not to `task`: `task` has no reviewer phase, so a human running
`/task:task` by hand never reaches a point where agents would matter. The rule from
`docs/DarkFactory.md` says that plainly, and the answer to the second question follows.

If a setting is ever needed, it goes in `Tasks.md` frontmatter, not `userConfig`.

## Steps

One sentence in `docs/DarkFactory.md` `### Signals: what else reads the work`: reviewers
run in sequence, and parallel reviewers wait for a measured reason. No skill text
changes, because the decision leaves the reviewer list as it is.

## Verification

The claim that parallel saves little is the one thing to check, and it is checkable
here: time the reviewers on a real diff.

```
Measure-Command { <run the reviewer on main...feature/review-signals> }
```

Run it once per reviewer. If the two together stay under about 45 seconds, the decision
holds. If the slower reviewer alone takes most of a minute, reopen the question.

## Open questions

1. **Is the timing a good enough reason?** The plan rests on two reviewers and small
   diffs. A repository with a slow reviewer or a large diff could reverse it. Confirm
   that the decision can be reopened on a measured case.
2. **Should the sentence go into `docs/DarkFactory.md` now?** The plan says yes, so the
   question does not come back unanswered. Confirm.
