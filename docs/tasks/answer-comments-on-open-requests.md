---
id: answer-comments-on-open-requests
status: in_review
priority: medium
kind: task
---

The protocol already says it: `task:task` lists `in_review`, with a request open, as an
agent transition, and `references/pull-request.md` gives the steps. `run-factory` does
not do it. It skips every `in_review` task except merged ones, so a question on an open
request gets no answer until a human acts. Seen on a real request: a reviewer asked why
the default was an empty list; nothing answered it.

- Add a pass step for `in_review` tasks with an open request: read every comment and
  review (`gh pr view <branch> --json comments,reviews` and the inline comments), act on
  or decline each, reply on the host, and record each as `acted` or `declined: <reason>`
  under `## Comments` on `main`. The task stays `in_review`.
- Narrow the "never does" bullet so it forbids only the human's transitions. Replying
  and recording are not transitions.
- The report line for such a task carries the comment count and what was done with it.
- The factory never resolves a thread or approves a request, as the protocol says.
- Verification: a throwaway request with one review comment. A pass replies on the host,
  records `## Comments`, and leaves the task at `in_review`. A second pass with no new
  comments replies to nothing.
- GitLab is out of scope: the protocol does not read merge request comments yet.

## AI review

* Round 1 (no reviewer skill resolved; reviewed by the factory inline): 0 findings. Checked that the comment step does not change code, that the "never does" bullet now forbids only the human's transitions, and that the report line for an open request names the comment counts.

## How to review

* This repo has `create_branch: false`, so the change is on `main`. Read the `run-factory` skill diff: the table row for an open request, the "never does" bullet, the new housekeeping bullet "Comment answers", and the report paragraph. Version 0.15.0.
* Decisions to confirm: the factory replies and records only, never changes code. A comment asking for a change is recorded as `declined` and a human sets `changes_requested`. Comment answers run with no limit, outside the one model task.
* Not run: the verification in the entry needs a throwaway request with a review comment. This repo has no request open for it, so the second-pass check is not run.