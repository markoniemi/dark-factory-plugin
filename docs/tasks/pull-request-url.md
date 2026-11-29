---
id: pull-request-url
status: planned
priority: medium
kind: task
branch: task/pull-request-url
---

- factory creates pull-requests, need url for prs

# Implementation Plan

## What already exists, and what is missing

The protocol owns pull request creation: with `create_pull_request` on,
`in_progress` → `in_review` opens the request as the `task` plugin's
`references/host.md` describes (`gh pr create` on a GitHub remote, `glab mr
create` on a GitLab one) and writes the URL into the task file as a `pr:` line
under the frontmatter. The host is read from `git remote get-url origin`, so no
URL has to be configured anywhere.

What is missing is **surfacing** it. An unattended pass writes the URL into a task
file and then reports `<id>: in_progress → in_review`, so a human watching a log —
or reading a `/loop` transcript, or a cron mail — has to open the task file to
find out where the review is. That is the gap this task closes: the factory's two
outputs, the pass report and `factory-status`, carry the URL.

## Steps

1. **The pass report** — in
   `plugins/dark-factory/skills/run-factory/SKILL.md`, the **Report** section:
   a task whose transition reached `in_review` or whose task file has a `pr:`
   line reports `<id>: <from> → <to> — <url>`. No `pr:` line (requests off, or
   nothing pushed) → the line stays as it is today. The URL is read from the task
   file, never constructed from the remote: the host wrote it, and a guessed URL
   is worse than none.
2. **`factory-status`** — in
   `plugins/dark-factory/skills/factory-status/SKILL.md`, the
   **Waiting on a human** group appends ` — <url>` to a task that has a `pr:`
   line, so the read-only view answers "where do I review this" without opening
   a file. The skill stays read-only.
3. **A request that was not opened** — `create_pull_request` is on and the
   transition reached `in_review` but no `pr:` line exists: the protocol reports
   the missing or unauthenticated `gh`/`glab` and stays where it is, so this is
   already a stopped pass. Add one line to the report rules naming it, so a log
   says "no request opened" rather than falling silent.
4. **Documentation** — `docs/DarkFactory.md`: one line in the pass description
   saying the report carries the request URL, and a line in the
   `create_pull_request` paragraph that `gh` or `glab` must be installed and
   authenticated inside the sandbox for the URL to exist at all. `README.md`: the
   guardrail bullet about never merging a request gains the URL mention.

## Verification

Markdown only, so nothing to unit test. The real proof needs a remote and a
request: run a task through `in_progress` → `in_review` in `dark-factory-demo`
with `create_pull_request: true` and `gh` authenticated, and check the pass report
line carries the same URL as the task file's `pr:` line. This repository runs with
`create_pull_request: false`, so nothing here exercises it.

## Open questions

1. **Is surfacing what the entry means?** The plan reads "need url for prs" as the
   report and status needing the URL. Two other readings: a configurable host URL
   for a self-hosted GitHub or GitLab (`gh`/`glab` already handle that through
   their own config), or writing the URLs into a log file the factory appends to.
   Which did you mean?
2. **Auth is a sandbox matter** — a token has to reach the container for `gh` to
   work. The plan only documents that. Should this task also say *how* (mounted
   `gh` config, `GH_TOKEN` in the sandbox environment), or is that the
   `CI/CD url` task's territory?

###
1. user can add a url to gh, glab or bitlocker where pr is created/tracked
2. gh auth is out of scope