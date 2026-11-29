---
id: pull-request-url
status: done
priority: medium
kind: task
branch: task/pull-request-url
---

- factory creates pull-requests, need url for prs

### answers

1. user can add a url to gh, glab or bitlocker where pr is created/tracked
2. gh auth is out of scope

# Implementation Plan

Rewritten after answer 1. The first plan read "need url for prs" as surfacing the
`pr:` line the protocol already writes; the answer asks for a URL a human can
**configure**, naming where requests are created and tracked, with Bitbucket
alongside GitHub and GitLab. Both halves are kept below, because the configured
URL is useless if nothing ever shows it.

## What the protocol already does, and where it ends

With `create_pull_request` on, the `task` protocol opens the request itself: it
reads `git remote get-url origin`, uses `gh` for a `github.com` remote and `glab`
for a GitLab one, and writes the URL into the task file as a `pr:` line. Its
host reference knows those two tools and nothing else.

So three things are missing, and only the first two belong to this plugin:

* **Nothing shows the URL.** A pass reports `<id>: in_progress → in_review` and
  `factory-status` lists the task, neither naming where the review is. A human
  reading a cron log or a `/loop` transcript has to open the task file.
* **The host is guessed from the remote.** A repository whose `origin` is not the
  review host — a mirror, a self-hosted instance under a different name, a
  Bitbucket repository pushed to from a GitHub fork — has no way to say so.
* **Bitbucket cannot be driven at all**, because the protocol's host reference
  has no entry for it. Adding one is a change to `task`, not to this plugin.

## Steps

1. **Configuration** — add one key to
   `plugins/dark-factory/.claude-plugin/plugin.json` `userConfig`:
   `pr_host_url`, string, default empty. Empty means what happens today: the
   protocol derives the host from `origin`. A value is the base URL of the host
   where requests are created and tracked, such as `https://github.example.com`
   or `https://bitbucket.org/acme/widgets`.
2. **What the factory does with it** — the factory does not open requests, so the
   key is not a second way to create one. It is used for two things, both inside
   `run-factory`:
   * **Tracking.** The URL is reported, and it is what the factory names when it
     has to say where a review is waiting.
   * **Refusing cleanly.** When `pr_host_url` names a host the protocol cannot
     drive — anything that is neither a `gh` nor a `glab` host — the factory says
     so before it starts the transition that would open a request, names the
     configured URL as the place a human must open it by hand, and leaves the
     task `in_progress`. It never invents a request or falls back to a local
     merge.
3. **Surface the URL in the pass report** — `## Report` in
   `plugins/dark-factory/skills/run-factory/SKILL.md`: a task whose task file has
   a `pr:` line reports `<id>: <from> → <to> — <url>`. The URL comes from the
   task file, never constructed from the remote or from `pr_host_url`, because
   the host wrote it and a guessed URL is worse than none. No `pr:` line, the
   line stays as it is today.
4. **Surface it in `factory-status`** —
   `plugins/dark-factory/skills/factory-status/SKILL.md`: the **Waiting on a
   human** group appends ` — <url>` for a task with a `pr:` line, so the
   read-only view answers "where do I review this". The skill stays read-only.
5. **Say when no request was opened** — `create_pull_request` is on, the
   transition reached `in_review`, and no `pr:` line exists: the protocol already
   stops on a missing or unauthenticated `gh`/`glab`, so add one report line
   naming it rather than letting a pass fall silent.
6. **Documentation** — `docs/DarkFactory.md`: `pr_host_url` in the configuration
   table, and a paragraph in the `create_pull_request` area saying the protocol
   creates the request from the remote, that `pr_host_url` names where requests
   live when the remote does not, and that Bitbucket needs upstream support
   before the factory can open anything there. `README.md`: one line.
7. **Authentication is out of scope** (answer 2). The documentation says a token
   must reach `gh` or `glab` inside the container and says nothing about how.

## Verification

Markdown and JSON only, so nothing to unit test. `plugin.json` parses, and
`pr_host_url` appears among its options:

```
Get-Content plugins\dark-factory\.claude-plugin\plugin.json -Raw | ConvertFrom-Json |
  Select-Object -ExpandProperty userConfig | Get-Member -MemberType NoteProperty
```

Behaviour needs a remote and a request: in `dark-factory-demo`, with
`create_pull_request: true` and `gh` authenticated, run one task to `in_review`
and check the report line carries the same URL as the task file's `pr:` line.
This repository runs with `create_pull_request: false`, so nothing here
exercises it.

## Open questions

1. **Bitbucket** — the factory cannot open a request there until `task`'s host
   reference learns `bb`/the Bitbucket API. Step 2 makes the factory refuse
   cleanly and name the URL for a human. Is that the wanted behaviour for now,
   and should a task be entered in the `task` repository for the upstream half?
2. **One key or two?** `pr_host_url` carries both "which host" and "where". The
   alternative is `pr_host` (`github` | `gitlab` | `bitbucket`) plus
   `pr_host_url`, which is more explicit and more to configure. One is proposed.
3. **Does the URL ever override the remote for creation?** The plan says no: the
   protocol creates requests from `origin`, and a factory that passed its own
   host to `gh` would be adding a rule to the protocol it promises not to add.
   Accept that, or should the factory pass `--repo` to `gh` when `pr_host_url`
   disagrees with the remote?

### answers, second round

2. one key.

Questions 1 and 3 went unanswered before implementation, so both were built as
the plan proposed: the factory refuses cleanly and names the URL for a human when
the host cannot be driven, and it never passes its own host to `gh`. Changing
either is a few lines of skill text. No task was entered in the `task` repository
for the Bitbucket half — entering work there is a human's.

## AI review

* Round 1 — reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...task/pull-request-url`. 0 findings:
  "Docs/config-only diff (README, DarkFactory.md, plugin.json, two SKILL.md
  files). No executable logic changed; the new `pr_host_url` setting and the
  reporting/refusal instructions are internally consistent across both skills."
  Nothing fixed, nothing left out of scope. No second round, because there were
  no fixes to re-review.

## How to review

Nothing is pushed (`create_pull_request: false`), so the work is the branch
`task/pull-request-url`, one commit. Five files.

1. `git diff main...task/pull-request-url -- plugins/dark-factory/skills/run-factory/SKILL.md`
   — the new **Where a request lives** section, and three changes in **Report**:
   a `pr:` line is quoted as `<id>: <from> → <to> — <url>`; the URL is read from
   the task file and never built; `create_pull_request` on with no `pr:` line
   says so. Check nothing instructs the factory to open a request or to pass its
   own host to `gh`.
2. `git diff main...task/pull-request-url -- plugins/dark-factory/skills/factory-status/SKILL.md`
   — the appended ` — <url>`, and the skill still read-only.
3. `git diff main...task/pull-request-url -- plugins/dark-factory/.claude-plugin/plugin.json`
   — `pr_host_url`, default empty. It parses and there are four keys:

   ```
   git show task/pull-request-url:plugins/dark-factory/.claude-plugin/plugin.json |
     ConvertFrom-Json | Select-Object -ExpandProperty userConfig |
     Get-Member -MemberType NoteProperty
   ```

   Run here on the working tree before the branch switch:
   `max_tasks_per_run`, `pr_host_url`, `review_rounds`, `review_skill`.
4. `git diff main...task/pull-request-url -- docs/DarkFactory.md README.md` — the
   fourth configuration row, the **Where a request lives** section (including the
   Bitbucket paragraph and auth being out of scope), and one README guardrail
   bullet.

**Not run, and it cannot be run here.** This repository has
`create_pull_request: false`, so no task file ever gets a `pr:` line and nothing
in it exercises the quoting, the refusal or the missing-`pr:` report line. Proving
it needs `dark-factory-demo` with `create_pull_request: true`, `gh`
authenticated, and `--plugin-dir` pointed at this working tree: run one task to
`in_review` and check the report line carries the same URL as the task file's
`pr:` line. The refusal path needs a `pr_host_url` on a Bitbucket host, which no
`gh`/`glab` can drive.
