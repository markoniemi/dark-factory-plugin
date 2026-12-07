---
id: ci-cd-url
status: plan_review
priority: medium
kind: task
branch: task/ci-cd-url
---

If there is CI/CD, its result must be part of review. Need url and auth method.

Depends on `review signals`: this is one signal kind slotted into the schema that
task settles. Plan it after that one, or it invents a configuration the schema
then contradicts.

# Implementation Plan

## What `review signals` already settled

`review signals` (pull request #4, merged on `origin/main`) built the check loop
into `run-factory`'s `## The check loop`. With `create_pull_request` on, CI **is**
already part of review:

* The factory waits for the request's checks with `gh pr checks <url>`, triages a
  failure like an AI review finding, fixes, pushes, and waits again, before it sets
  `in_review`.
* There is no URL to configure: the URL is the request's own, read from the `pr:`
  line.
* There is no auth method to choose: `gh` holds the credential. The factory never
  holds a token.

So the entry's two needs, "url and auth method", are empty for the configuration
this repository runs. That was open question 4 of the `review signals` plan.

## What is left

Two things, one of them a bug in the documentation:

1. **`docs/DarkFactory.md` contradicts itself.** The paragraph under the
   CI-and-Sonar table (lines 148-157 on `main`) still says a failing check
   "records, it does not gate", and that "a pass therefore reads them later, on a
   task already sitting at `in_review`". That was true before `review signals`.
   `### Signals: what else reads the work`, a few lines further down, says the
   opposite and is the current rule: the loop runs inside the transition, before
   `in_review`. A reader who stops at the first paragraph gets the old behaviour.
2. **The requests-off case.** With `create_pull_request: false` the factory reads
   no check at all. The table in `DarkFactory.md` says that case would need "one
   URL per system, and a token the factory would hold". Whether anyone runs it is
   open question 1. Nothing is built for it in this plan.

## Steps

1. `docs/DarkFactory.md`: replace the stale paragraph (lines 148-157) with one
   sentence pointing at `### Signals: what else reads the work`. Keep the table
   above it, which is still right.
2. No skill change and no `plugin.json` change, so no version bump. This is a
   documentation-only fix.

## Verification

Markdown only. Read `DarkFactory.md` top to bottom and confirm that no paragraph
still says checks are read after `in_review`:

```
git grep -n -i "reads them later\|records, it does not gate" docs/
```

That command should find nothing.

## Open questions

1. **Does any project run the factory with `create_pull_request: false` and CI?**
   If not, step 1 is the whole task. If yes, name the CI system. GitHub Actions
   would need no token: `gh api repos/{owner}/{repo}/commits/<sha>/check-runs`
   reads it. Any other system needs a URL and a token, and that is a new plan.
2. **Should this repository get a CI workflow,** so that the check loop can be
   tested? `review signals` raised this as its open question 5. The loop shipped
   with only its empty-checks exit tested. Adding a workflow is new work, so it
   would be a new backlog entry, which is yours to add.
3. **Or cancel this entry** and move step 1 to another task. Cancelling is yours.
