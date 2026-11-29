---
id: the-clean-tree-rule-deadlocks-on-backlog-edits
status: cancelled
priority: high
kind: bug
branch: bug/the-clean-tree-rule-deadlocks-on-backlog-edits
---

The pre-flight refuses a dirty tree, and a human's status change lives in
`docs/tasks/Tasks.md`, so the edit that tells the factory what to do is the edit
that stops it. Every pass then reports the same one-line diff and moves nothing
until a human commits by hand — which is not unattended.

The rule has four reasons, and only the first survives for a backlog edit:

1. **Branch switching** — lazy branches mean a checkout mid-pass, and
   uncommitted changes either ride along into the task branch or make git refuse
   the checkout and kill the pass. This one is real.
2. **Commit contamination** — a factory commit would carry edits it did not
   write. The factory commits by explicit pathspec, not `git commit -a`, so this
   does not apply to a file it never names.
3. **False review claims** — `## How to review` says the work is the branch diff.
   A backlog status flip is not work; it is input.
4. **Nobody is watching** — failing early is cheap. True, but failing on the
   human's own instruction is not failing early, it is refusing to start.

So narrow it: dirty **outside** `docs/tasks/` stops the pass as it does today;
dirty **inside** `docs/tasks/` is the human's status input, which the backlog
mirror rule already says to read and work from — commit those edits as their own
commit first, then run the pass with a clean tree.

Decide where the narrowed rule belongs: this plugin's pre-flight, or upstream in
`task`, which owns the mirror rule the narrowing leans on.

# Implementation Plan

## Where the rule belongs

The clean-tree rule is **the factory's own**, not the protocol's: it lives in
`run-factory`'s **Before anything**, and nothing in `/task:task` requires a clean
tree. So narrowing it needs no upstream change, and the plugin's claim to add no
rules to the protocol is untouched — this is the plugin editing a rule it already
owned.

What the narrowing *leans* on is the protocol's, and already written there: the
backlog mirror says a human's changed brackets are copied into the task file and
worked from, and `commit_state_changes: true` says a status change is a commit of
its own, on `main`. The factory committing a bracket edit the human left
uncommitted is therefore the mirror rule being completed, not a new rule. Nothing
to add upstream.

One thing makes the narrowing safe only now: reason 1 above, the real one. Because
the 0.13.0 work put the state on `main` and the pre-flight refuses
`commit_state_changes: false`, the commit happens on `main` before any checkout,
so the tree is clean by the time a lazy branch is made. Under the old rule a
`docs/tasks/` edit belonged to the branch and committing it in the pre-flight
would have been wrong.

## Steps

1. **`run-factory`'s pre-flight** — in
   `plugins/dark-factory/skills/run-factory/SKILL.md`, step 1 becomes two
   branches instead of one refusal:
   * Dirty **outside** `docs/tasks/` → stop and report, as today.
   * Dirty **only inside** `docs/tasks/` → commit those paths as one commit of
     their own on `main` before step 2 reads the backlog, with a message naming
     it as the human's input (`docs: the human's backlog edits`), then carry on.
   * Dirty in **both** → stop and report, committing nothing. A pass does not
     half-clean a tree it is about to refuse.
   * Untracked files still pass, unchanged.

   The commit is by explicit pathspec (`git add -- docs/tasks`), never
   `git commit -a`, which is what keeps reason 2 answered.
2. **The report names it** — the pass report gains a line when it committed on the
   human's behalf: the commit and the files it covered. A factory that commits a
   human's edit silently is worse than one that refuses, because the human cannot
   tell their half-typed entry from their finished one.
3. **Order matters, and must be stated** — the commit happens *before* step 2
   reads `Tasks.md` and the task files, so the pass reads its own committed copy
   and the backlog mirror has one source. Reading first and committing later would
   let a pass act on a status it then commits as something else.
4. **Say what it does not cover** — the narrowed rule commits the whole of
   `docs/tasks/` when anything in it is dirty, not only bracket lines. That is
   deliberate: adding a backlog entry is how work enters, and an entry plus its
   status arrive in one edit, so a rule that accepted only frontmatter-shaped
   diffs would refuse the common case. State it in the skill so it is a decision,
   not an accident.
5. **Documentation** — `docs/DarkFactory.md`: the **What it does not solve**
   bullet at line 192 lists "a dirty tree" among the things that stop a pass;
   it becomes a dirty tree *outside* `docs/tasks/`, with one sentence on the
   backlog-edit case. `README.md`: the guardrails list has no clean-tree bullet
   today — add one line, since this is now a behaviour a reader would want to know
   before pointing cron at it.
6. **`factory-status`** — read-only and never checked the tree, so no change
   expected. Confirm by reading it.

## Verification

Markdown only: no build, no unit test harness, so steps 1–5 are proved by reading.
The behaviour is proved in `dark-factory-demo` with `--plugin-dir` pointed at this
working tree, in three runs:

1. Edit a bracket in `docs/tasks/Tasks.md`, leave it uncommitted, run
   `/dark-factory:run-factory`. Expect: a commit covering `docs/tasks`, the report
   line naming it, and the pass then advancing that task.
2. Dirty a file outside `docs/tasks/`, run a pass. Expect the refusal, unchanged.
3. Dirty both, run a pass. Expect the refusal and **no** commit — `git log` shows
   nothing added.

This repository is itself the reproduction: the deadlock has needed a manual
commit on every pass of this session.

## Open questions

1. **Scope of the commit.** Step 1 commits all of `docs/tasks/` when any of it is
   dirty. The alternative is to commit only diffs that touch nothing but brackets
   and `status:`/`priority:` frontmatter, and refuse anything else — precise, but
   it refuses a new entry written in the same edit as its status, which is the
   normal way work arrives. Keep the broad version, or the narrow one?
2. **A half-finished edit.** Cron can fire mid-sentence, and the pass would commit
   a partly written entry. The plan accepts that: a bracket that names no known
   status is not a status the factory owns, so the entry is skipped and the next
   pass picks up the finished version. Accept it, or should the pass refuse to
   commit when any bracket in `Tasks.md` names no valid status?
3. **`docs/tasks/README.md` and task-file prose.** Both are ordinary documentation
   by the protocol's reckoning, yet they sit in the directory the pass would
   commit. Committing them is harmless but it is not "status input". Leave them in
   scope for simplicity, or exclude them by path?
4. **Untracked files.** Step 1 passes them today and this plan keeps that, so an
   untracked task file stays uncommitted indefinitely. Out of scope, or should the
   pre-flight commit untracked files under `docs/tasks/` too?

### answers

factory is not for hands-on use, it is mainly for unattended work. any uncommitted change should stop factory, only exception is untracked files. use must commit status change in tasks-file.