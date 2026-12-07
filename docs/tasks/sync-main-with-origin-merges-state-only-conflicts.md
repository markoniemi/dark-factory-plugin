---
id: sync-main-with-origin-merges-state-only-conflicts
status: in_progress
priority: medium
kind: task
branch: task/sync-main-with-origin-merges-state-only-conflicts
---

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