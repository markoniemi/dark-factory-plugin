---
id: init-skill
status: plan_review
priority: low
kind: task
branch: task/init-skill
---

- Init skill that reads config values from project files or asks them from user.
- Checks that there is task-plugin present or skills required for running tasks. Runs task-plugin init if not found?

# Implementation Plan

## The entry's three asks, checked against the protocol

The entry lists three things an init skill would do. The protocol already rules on
two of them, so the plan starts there.

| Ask | Verdict | Why |
| :- | :- | :- |
| Read config from project files | Yes, and the factory already does it | The protocol's **Configuration** reads `Tasks.md` frontmatter. The pre-flight reads it on every pass. |
| Ask the user for config | **No** | The protocol says a setting is never answered per machine: "a key is either written down in the project … or left at its default". An init that asks would make a value only one machine knows. |
| Check task-plugin is present | Partly | A skill cannot reliably check that a plugin is installed. A missing `task` shows up as the protocol skill not loading, which `run-factory` already names as its first read. |
| Run `task:init` when not found | **No, not automatically** | `/task:init` creates a backlog for a human who asks for one. The factory creating one unasked is entering work, and entering work is a human's. |

## Decision

**No new skill.** Everything the entry needs is either already in the pre-flight or
should be a stop message, and a skill would duplicate `factory-status`. Adding it means a
new surface for the same checks, which is the duplication finding 6 of `docs/SkillSize.md`
already warns about.

## Steps

1. **`run-factory` `## Before anything`, step 2** — if `docs/tasks/Tasks.md` does not
   exist, stop and say: run `/task:init` to create the backlog. Do not run it.
2. **Missing config keys** — a key absent from the frontmatter takes its default, and the
   report says so once: `using default: squash_on_merge = true`. The protocol already
   allows this, since defaults are the third level of precedence.
3. **A bad value stops the pass** — already the protocol's rule for a value that is
   neither `true` nor `false`. Nothing to add, only a sentence confirming it.
4. **Plugin presence** — if the protocol skill cannot be loaded, the pass stops with
   "task plugin not available" and does nothing else. This is the same failure as
   step 1 seen from the other side.

## Verification

Each stop is reachable here, which is the advantage of keeping it in the pre-flight:

* Rename `docs/tasks/Tasks.md` on a scratch copy and run the pass: it must stop and name
  `/task:init`, and create nothing.
* Remove `squash_on_merge` from the frontmatter on a scratch copy: the report names the
  default and the pass goes on.

Neither is run yet. Both are cheap, and they belong in the first change that touches
`run-factory`'s pre-flight.

## Open questions

1. **Does a plugin dependency get enforced?** The README says "Requires the `task`
   plugin", but nothing in the manifest declares it. If Claude Code does not enforce it,
   step 4 is the only guard. Is there a manifest key for a dependency, and is it honoured?
2. **Should the stop in step 1 be a report only, or may a named run still proceed?** A
   named run needs the backlog too, so the plan says stop. Confirm.
