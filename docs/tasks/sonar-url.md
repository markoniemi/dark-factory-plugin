---
id: sonar-url
status: plan_review
priority: medium
kind: task
branch: task/sonar-url
---

If there is sonarqube, its result must be part of review. Need url and auth
method.

Depends on `review signals`, for the same reason as `CI/CD url`.

# Implementation Plan

## What `review signals` already settled

`review signals` (pull request #4, merged on `origin/main`) built the check loop:
with `create_pull_request` on, the factory waits for the request's checks with
`gh pr checks <url>` and acts on a failure before it sets `in_review`.

**A Sonar that decorates the request is already covered.** SonarCloud, and
SonarQube Developer Edition or higher with pull request decoration set up, post
the quality gate to the request as a status check. That check is one row of the
`gh pr checks` output. It needs no URL and no token, and nothing in the factory
changes.

## What is left: a Sonar that posts nothing to the host

Some setups never report to the request:

* **SonarQube Community Edition** analyses only the main branch. It has no branch
  or pull request analysis, so there is no verdict on a task branch to read, with
  any URL or token. Nothing the factory builds can change that.
* **SonarQube Developer Edition or higher without decoration** has a per-branch
  verdict, but only in its own API:
  `GET <sonar-url>/api/qualitygates/project_status?projectKey=<key>&pullRequest=<id>`.
  Reading it needs exactly what the entry asks for:
  * **URL and project key**: these describe the repository, not the person, so
    they belong in the `Tasks.md` frontmatter beside the other project settings.
    `### Which plugin owns a setting` says so.
  * **Auth**: a user token. It must never go in `Tasks.md`, which is committed.
    Read it from an environment variable, for example `SONAR_TOKEN`, which is the
    name Sonar's own scanners use. This would be the first secret the factory
    reads, which `review signals` deliberately avoided.

The second case is real work, and it would only be built for a project that has it.

## Steps

The answer to open question 1 decides the steps.

**If the Sonar decorates the request, or there is no Sonar:**

1. `docs/DarkFactory.md`, `### Signals: what else reads the work`: add one
   sentence: a Sonar quality gate posted to the request is a check like any other,
   and a Sonar that posts nothing to the host is out of scope.
2. No skill change, no `plugin.json` change, no version bump.

**If it is Developer Edition or higher without decoration:** this plan goes back
to `planning` and is rewritten to cover the frontmatter keys (`sonar_url`,
`sonar_project_key`), the `SONAR_TOKEN` read, polling the quality gate inside the
check loop, and what happens when the token is missing. A missing token would be
recorded and the pass would continue, the same as an unreadable host.

## Verification

For the documentation-only route: read the new sentence in context, and check that
`git grep -n -i sonar docs/DarkFactory.md` shows no claim that Sonar needs a URL
when `create_pull_request` is on.

## Open questions

1. **Which Sonar, if any, does a project running the factory use?** SonarCloud,
   SonarQube with pull request decoration, SonarQube without decoration, or
   Community Edition? Only the third needs a URL and a token.
2. **Or cancel this entry,** if no project here runs Sonar. Cancelling is yours.
