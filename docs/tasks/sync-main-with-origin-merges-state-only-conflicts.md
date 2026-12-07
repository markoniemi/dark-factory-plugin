---
id: sync-main-with-origin-merges-state-only-conflicts
status: in_review
priority: medium
kind: task
branch: task/sync-main-with-origin-merges-state-only-conflicts
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/10

The pre-flight rule stops on a diverged `main`, and that is the normal state, not an
edge case. Local `main` gets a status commit at every transition, and the host gets
its own squash when a request merges. So after any merged PR the two diverge, and
every pass since PR #6 has stopped and needed a manual sync. `pre-flight syncs main
with origin` implemented the stop, and this entry changes it.

The plan that set the stop argued that a merge must never happen unattended, since
local `main` holds the status history. That was wrong. A merge keeps every commit on
both sides, and the only real risk is a conflict. The conflicts so far were all in
`docs/tasks`, which is state, not code.

The rule should become:

* **Diverged, conflicts only in `docs/tasks/`:** merge `origin/main` into `main`, keep
  local's side of each task file, and commit the merge.
* **Diverged, any other conflict:** `git merge --abort`, stop, and name the files.
* **Behind only:** fast-forward, as now.
* **Ahead only:** continue and report the unpushed count, as now.
* **Pushing stays the human's.** A merge leaves local ahead, not diverged, so the next
  pass continues and reports the count.

## AI review

* Round 1: reviewer `/code-review` (built-in, the `auto` choice), effort `low`, on
  `main...task/sync-main-with-origin-merges-state-only-conflicts`. 0 findings, so
  there was no fix commit and no round 2.
* Checks: `gh pr checks` on pull request #10 printed "no checks reported". This
  repository has no CI, so this is the empty case.
* Noted by the reviewer, not a defect: `git checkout --ours` keeps local's whole
  copy of a conflicted file. Origin's changes elsewhere in that same file are
  dropped too, even the ones that would have merged cleanly. That follows this
  entry's rule ("keep local's side"), but see the risk below.

## How to review

The work is on `task/sync-main-with-origin-merges-state-only-conflicts`, pull
request #10, in one commit (`fbbe047`). It changes 3 files:

```
git diff --stat main...task/sync-main-with-origin-merges-state-only-conflicts
```

1. Read step 1a in `plugins/dark-factory/skills/run-factory/SKILL.md` on the
   branch. A diverged `main` now merges `origin/main`. When every conflict is under
   `docs/tasks/`, local's side is kept. Any other conflict makes the pass abort and
   stop. The `## Report` section has three new sync lines.
2. `docs/DarkFactory.md`, `## Where task state lives`, says the same in prose.
3. `plugin.json` is version `0.11.0`.
4. The rule was tested in throwaway repositories under the session scratchpad,
   copying the steps from step 1a:
   * Diverged with a conflict only in `docs/tasks/a.md`: before the merge
     `rev-list` printed `1 1`, and after it printed `2 0` (ahead only). `a.md` kept
     local's `status: done`.
   * Diverged with a conflict in `code.txt`: `git merge --abort` left a clean tree
     at the local `HEAD`.

**Not run.** No pass has run against a real diverged `main` yet. The next pass on
this repository will be the first: `main` is ahead of `origin` now, and the host
gets a squash commit when #10 merges.

**Risk to judge.** `Tasks.md` is under `docs/tasks/`. Suppose a human adds a
backlog entry through a pull request on the host, and that edit conflicts with a
local status change somewhere else in `Tasks.md`. Keeping local's whole file
drops the new entry without any error. The merge commit still holds both
parents, so the entry can be recovered, and the report names the file. The
alternative is a line-level merge, which would need the factory to resolve
conflicts by hand.
