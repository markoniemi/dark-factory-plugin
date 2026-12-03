---
id: review-signals
status: in_review
priority: medium
kind: feature
branch: feature/review-signals
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/4

Today one thing reads the factory's work before a human does: the AI review, one
reviewer resolved from `review_skill`. CI results, a Sonar verdict and a second
reviewer are all the same missing idea — **something other than the human has an
opinion about this branch, and the factory should carry it to the gate.** Planned
separately they would each invent their own configuration; this entry settles the
shape once.

In scope:

- **The signal schema.** What a signal is (a kind, where it lives, how it is
  read), and where the list of them is configured.
- **A list of reviewers**, which is `review_skill` becoming many instead of one.
  The resolution order and `review_rounds` already exist; this extends them.

Two questions the plan must answer, because no existing task has:

- **Auth.** `pull-request url` ruled authentication out of scope and was right to:
  `gh` and `glab` hold their own credentials outside the factory. A CI or Sonar
  API call does not, so the factory would hold a token. That answer cannot be
  inherited.
- **Gate or record?** The AI review's precedent is that an unfixed finding still
  reaches `in_review` with the finding written down, and only a failing test or
  build stops a pass. Does a red CI run follow that, or block? This decides
  whether signals are informational or a gate, which is the whole design.

Out of scope: the signal kinds themselves. `CI/CD url` and `Sonar url` follow
once the schema exists.

# Implementation Plan

**Amended at `plan_review`**, after the workflow this feature serves was stated:
the AI implements on a branch, tests, runs the local reviewer, opens the request,
*then reads CI, Sonar and comments and acts on them*, and a human merges. Two
answers changed. **Gate or record is now "act"** — the first draft said report only,
and its reason (waiting blocks the transition) was reasoning from an interactive
session rather than an unattended one. **The loop lives inside
`in_progress` → `in_review`**, not in a later pass. The auth answer, the Sonar
collapse and the config blocker are unchanged. `task` will gain
`in_review` → `done` for a merged request but does not have it yet, and nothing
here waits on it.

## The premise is half right, and the half that is wrong is the design

The entry's purpose is correct: one idea is missing, and it is *something other
than the human has an opinion about this branch*. The entry then assumes one
**schema** follows from one purpose. It does not. A reviewer and a check differ in
every property a schema would have to describe:

| | A reviewer | A check |
| :- | :- | :- |
| Who runs it | the factory invokes it | the push triggers it, elsewhere |
| When the answer exists | inside the transition, synchronously | minutes later, asynchronously |
| What the factory can do | run it, read findings, fix, run again | **wait** for it, read findings, fix, push, wait again |
| `pending` | never — it returns or it errors | the normal state for minutes after the push |
| Configuration needed | which ones, how many rounds | none for the signal; one timeout for the wait |
| Exists today | `review_skill`, `review_rounds` | nothing |

One schema over both would carry a field meaningless to half its members — a
timeout and `pending` mean nothing to a reviewer, and a reviewer needs no remote at
all. So this plan settles **one purpose, two shapes**: the mechanisms differ, and
what the factory does with the answer is the same in both — triage it, fix what is
in scope, and never let it move a status.

That still does what the entry wanted, which was to stop `CI/CD url` and
`Sonar url` inventing a configuration each. It stops them by concluding they have
no configuration to invent.

## Answering the entry's two questions

### Auth: no token, in any configuration

The entry assumed a CI or Sonar API call, which would need a secret the factory
holds. With `create_pull_request` on that call does not happen, because the checks
hang off the request and `gh` already holds the credential. `location of review`
established this and it decides the question. All three configurations:

| Configuration | Where a check lives | How it is read |
| :- | :- | :- |
| `create_pull_request: true` | on the request | `gh pr checks <url>` — the URL from the `pr:` line |
| `create_pull_request: false`, branch never pushed | nowhere; CI never ran | **no signal exists** — nothing to configure |
| `create_branch: false`, work pushed on `main` | on the commit | `gh api repos/{owner}/{repo}/commits/<sha>/check-runs` |

So the factory never holds a token, and `pull-request url`'s answer **is**
inheritable after all — not because authentication is out of scope, but because
`gh` and `glab` are the credential in every case.

**Sonar collapses almost entirely.** A Sonar wired into the host posts its quality
gate as a status check, so it is one row of the same `gh pr checks` output and
needs no separate reading, no URL and no token. The one case that would need both
is a SonarQube that posts nothing to the host. This plan declares that case out of
scope until someone has one, rather than building configuration for a setup
nobody here runs.

### Gate or record: act, and never move a status

The entry framed this as informational-or-gate. The workflow this feature serves is
neither — it is a loop:

> implements in branch, runs test, runs local review agent, makes PR, checks for
> CI build, Sonar findings and comments on PR, acts on them and commits changes

So the factory **acts**: it waits for the answer, triages it, fixes what is in
scope, commits, and asks again. A signal is a loop input, exactly like an AI review
finding.

What `location of review` settled still holds, in its narrow form: **a signal never
moves a status.** A red check does not set `changes_requested` and a green one does
not set `approved`. It changes the code, and the status is set at the end of the
transition as it always was.

An earlier draft of this plan concluded the factory should only *report*, on the
grounds that waiting blocks the transition for minutes. That reasoning came from an
interactive session. **The factory is unattended — nobody is waiting**, so a pass
that sleeps costs nearly nothing, and the real cost is sizing rather than design:
with `max_tasks_per_run: 3` a pass runs as long as three CI cycles in series.

### Where the loop lives: inside the transition, with no new status

`in_progress` → `in_review` already pushes the branch, opens the request, writes the
`pr:` line and **then** sets the status. The request therefore exists while the task
is still `in_progress`, which is the opening this needs:

1. commit the code, the tests and the documentation — unchanged
2. the local AI review and its fix rounds — unchanged
3. push, open the request, write the `pr:` line — unchanged
4. **poll the request's checks until they settle, or the timeout expires**
5. **triage, fix what is in scope, commit, push, and go back to 4**
6. set `in_review`

No new status and no protocol change. `in_review` then means something stronger
than today: the tests pass, the local reviewer has been round, and the host's checks
have settled.

Two readers remain for a task **already** at `in_review`, one query each: a later
pass reports the verdict on that task's line, and `factory-status` reports it on
demand. Those two only report, because the factory may not act on an `in_review`
task.

This is the query step the cancelled `merged but not approved is invisible` task
built, salvaged here deliberately. **It is not the part that moved upstream.** That
part asked *what a merged request means for a protocol status*, which is a
transition question and so `task`'s. A check's state asks nothing about status:
nothing is inferred from it, it is printed. Reading it is the factory's by the rule
`location of review` wrote — the plugin whose text acts on the value owns it, and
only factory text acts on this one.

### PR comments split in two, and only half is in scope

The workflow lists comments beside CI and Sonar. They do not behave alike.

**Before `in_review`** there are none. The request is seconds old and nobody has
looked, so waiting for a comment inside the transition means waiting for a human —
which is the gate itself, not a signal.

**After `in_review`** the protocol already carries them: a human comments, sets
`changes_requested`, and the factory fixes what the review asked. That route exists
and needs nothing from this task.

What does **not** map is the factory reading comments off a task sitting at
`in_review` without a status change. `run-factory` says an `in_review` task "is
skipped, not nudged", and nothing here changes that. So comments are in scope only
in the form the `changes_requested` route already handles.

## The upstream route this plan must not write

`task` will gain `in_review` → `done` for a merged request. It does not have it yet.

So this plan writes nothing about it. A rule that lives only here is unreachable
text, because `run-factory` hands every disagreement back to the protocol — which is
how `pr_host_url` died. What the plan does instead is name the lines that need
editing on the day the route lands:

* `## What the factory never does` lists `in_review` → `approved` among the
  human-only moves and says an `in_review` task "is skipped, not nudged". The new
  route makes half of that wrong: `in_review` → `approved` stays a human's, while
  `in_review` → `done` on a merged request becomes the factory's.
* `## What the factory may do` gains an `in_review` row at the same moment.
* The same change is what would later permit reading PR comments off an `in_review`
  task, so these arrive in that order and not the other.

**Nothing in this task waits on it.** The loop above is entirely before
`in_review`, so it works today, landing through `approved` with a human setting it
by hand as now.

## The blocker: the three config keys are unreadable today

`review_skill` becoming many extends a key nothing reads. Verified in this
repository:

* `grep -r 'user_config' .` finds **no** `${user_config.*}` in either `SKILL.md`.
  Both skills name the key and its default in prose, so the default is always
  what runs.
* `~/.claude/settings.json` → `pluginConfigs."dark-factory@dark-factory-plugin"`
  holds one key, `require_sandbox: false`, which this plugin does not declare
  (finding 10 of `docs/SkillSize.md`). None of the three real keys has a value.
* The interpolation mechanism itself renders literally when a key is unset. This
  session's own injected protocol text shows it: task-plugin's `create_branch`
  and `create_pull_request` arrived as real `false` because `pluginConfigs` sets
  them, while `squash_on_merge` arrived as the literal string
  `${user_config.squash_on_merge}` because nothing does.

So a list in `review_skill` is text a human can read and the factory cannot. Three
honest options, and the choice is open question 1:

* **Wire it** — use `${user_config.review_skill}` in `run-factory` and accept that
  an unset key renders literally, which the skill must then treat as "unset, use
  the default". Cheap, and it makes all three keys live.
* **Build the list anyway**, documented as configuration that works once the layer
  does. This is how `pr_host_url` died: text nothing reached.
* **Drop the config layer** and take the list from the project, next to the four
  keys already in `Tasks.md` frontmatter — which is where every other setting that
  describes *this repository rather than this person* already lives. task-plugin's
  own backlog has `remove-the-plugin-config-layer` arguing the same thing.

The third is most consistent with `### Which plugin owns a setting`, and it is the
largest change. The plan does not pick for you.

**The loop makes this urgent rather than tidy.** As long as every key had a
sensible default, an unreadable config layer was only cosmetic — the default ran
and nobody noticed. The timeout is the first value where the right number depends
on the project: a repository whose CI takes forty seconds and one whose CI takes
twenty minutes cannot share it. A setting that describes *this repository rather
than this person* is also exactly what `### Which plugin owns a setting` says
belongs in `Tasks.md` frontmatter, which is the third option above.

## Steps

1. **`docs/DarkFactory.md` — `### Signals: what else reads the work`.** The
   two-shapes table, the three-configuration auth answer, the loop and its bounds,
   and "a signal never moves a status" by cross-reference to
   `### Which plugin owns a setting`. One home, because finding 6 is that four
   rules live in five copies.
2. **`run-factory` `## The AI review` — reviewers become a list.**
   * `review_skill` accepts several, comma-separated.
   * `auto` is unchanged: first-of-four, so no existing default changes
     behaviour.
   * `review_rounds` applies to the **set**, not per reviewer, or rounds multiply
     by reviewers.
   * A reviewer that is missing or errors is **skipped with a note**, and the
     others still run. Today's single-reviewer fallback to "review the diff
     yourself" fires only when *no* reviewer resolved.
   * Triage the **union** of findings. No dedupe is claimed: nothing gives a
     finding a stable identity, so two reviewers reporting one issue is one fix,
     recorded once, and the `## AI review` line says both named it.
3. **`run-factory` `## The AI review` — the check loop**, as its own numbered
   phase after the push and before the status is set: poll the request's checks,
   triage what fails, fix, commit, push, poll again. Bounded by a timeout and by
   its own round budget (open question 2). On the timeout: set `in_review` with
   "the checks never settled" recorded, because the work is done and the human gate
   is next anyway.
4. **`run-factory` `## The pass` — split local failure from remote.** Step 4 today
   says to stop the whole pass at the first failing test. A *local* failing test or
   build still does. A *remote* check failure is a finding to fix inside the rounds,
   which is the AI review's precedent and the opposite of a stop.
5. **`run-factory` `## Report`** — an `in_review` task with a `pr:` line carries
   the check verdict, with the degrade-never-stop rule salvaged from the cancelled
   bug: a host that cannot be reached changes nothing, is said once, and never stops
   the pass. Say the timeout on a task's line when it fired.
6. **`factory-status`** — the same suffix from the same single query, degrading to
   what is available offline, which is your answer to that question on the cancelled
   task.
7. **`plugin.json`** — `review_skill`'s description says a list is allowed.
   **One new value, not a new signal key.** The entry feared each signal kind
   inventing configuration and it was right to: none of them needs any, because
   `gh` is the credential. The *loop* needs one number, the timeout — and where it
   lives is open question 1, not a free choice, because a key in `userConfig` is a
   key nothing reads.
8. **Version bump.** Both skills change behaviour, and one cached version holding
   two behaviours is finding 8.

## Verification

Markdown only, so nothing to unit test. The reviewer half is testable here; the
check half is not, and that is the honest limit of this task:

* **Reviewers, testable.** Two reviewers exist on this machine — `/code-review`
  and `ponytail:ponytail-review` — and `reduce skill size` is the evidence that a
  list is worth having: `/code-review` returned 0 findings on that markdown diff
  while `ponytail:ponytail-audit`, invoked by hand, returned ten. Different
  reviewers see different things, which is the whole argument for more than one.
* **Checks, not testable in this repository.** There is no `.github` directory and
  no workflow — `sbxenv.yaml` is the only YAML here. So every query returns empty,
  which is what `reduce skill size` already observed:
  `gh pr checks 1` → exit 1, "no checks reported on the 'task/reduce-skill-size'
  branch". The **empty** case is therefore the only one provable here; green, red
  and pending will be stated as untested rather than claimed.
* **Degradation, testable:** `$env:PATH = "C:\Windows\System32"; gh pr checks <url>`
  → `gh` not found, and both skills must print what they printed before.
* **The loop is the part that cannot be proved here at all.** Polling, the timeout,
  and the fix-and-push-again round are the core of the feature and every one of them
  needs a check that actually runs. With no workflow in this repository the loop
  exits immediately on an empty answer every time, which exercises the exit and
  nothing else. This is the strongest argument for open question 5, and it is why
  the limit is written here rather than discovered after merging.

## Open questions

1. **The config layer** — which of the three options above? Wire
   `${user_config.*}`, write settings the factory cannot read, or move them into
   `Tasks.md` frontmatter where the project's other settings live. The timeout
   forces the question: it is the first value with no sensible default, so this is
   the one answer that changes what gets built.
2. **The loop's bounds.** Two numbers and a rule, and none of them can be guessed:
   * **How long does the transition wait** for checks that will not settle?
   * **What happens at the limit** — the plan says set `in_review` with it
     recorded, since the work is done and the human gate is next. Or stop the task
     at `in_progress` and leave it for the next pass?
   * **Does a remote fix round share `review_rounds`' budget?** It must not, or one
     red build starves the local reviewer of the rounds it was given. Separate
     budgets, or one larger shared one?
3. **Reviewers in sequence or in parallel?** They are read-only on one diff, so
   parallel is safe and several times faster, but it needs subagents and
   `use agents [planning, low]` is the entry that asks whether this plugin should
   use them at all. Plan the list as sequential and let that entry upgrade it, or
   order `use agents` first?
4. **`CI/CD url` and `Sonar url` — do they survive?** If auth is `gh` and a check
   needs no URL, both entries are empty as written: there is no URL to configure
   and no auth method to choose. Cancelling or rewriting a backlog entry is yours,
   so the plan only reports that their premise is gone.
5. **Should this repository get CI, so the loop can be exercised?** This is no
   longer a nicety. The loop is the feature, and without a workflow it ships with
   only its exit path proved. Adding one is new work and entering it is yours — say
   if you want it and it becomes an entry, not part of this task.

## AI review

* Round 1 — reviewer: `/code-review` (built-in, the `auto` choice), run at `low` on
  `main...feature/review-signals`. 1 finding: `run-factory`'s reviewer list said the
  fallback is "step 4", which is `Record it`, so a pass with no reviewer could record
  a review that never ran. Fixed in `cce2a5c`: it now points at option 4 of the list.
  Nothing left out of scope.
* Round 2 — `/code-review` (`low`) on `cce2a5c` only. 0 findings. The round was
  needed because the fix was itself code under the protocol's rule that fixes are
  re-reviewed.

## How to review

The work is on `feature/review-signals`, pull request #4, three commits: the code
(`e3365d7`) and the two review fixes (`cce2a5c`). It changes the factory's text and
the manifest, not the protocol, so nothing in `task` changes.

1. See the shape of it:

   ```
   git diff --stat main...feature/review-signals
   ```

   Four files: `docs/DarkFactory.md`, `plugin.json`, both `SKILL.md`.

2. The manifest still parses, is version `0.6.0`, and has three keys. `review_skill`
   takes a list now; the other two are unchanged:

   ```
   git show feature/review-signals:plugins/dark-factory/.claude-plugin/plugin.json |
     ConvertFrom-Json | Select-Object -ExpandProperty version
   ```

3. Read `## The check loop` in `run-factory/SKILL.md` on the branch. It sets the
   limits: a 20-minute wait, a separate budget of two fix rounds, and the rule that a
   check which never settles or cannot be read goes to `in_review` recorded, not a
   stop.

4. The checks on this request, which is the only check that could run here:

   ```
   gh pr checks https://github.com/markoniemi/dark-factory-plugin/pull/4
   ```

   Output: `no checks reported on the 'feature/review-signals' branch`, exit 1. The
   repository has no CI, so this is the empty case and nothing else.

**Not run, and not provable here.** The green, failing, pending and timed-out verdicts
have no real check to read, so the loop has been read, not run. Nor has the
unreadable-host path. The factory sets `in_review` on a request that has no checks to
wait for, which is the only route this repository can exercise.

**The host reference is missing.** The protocol says to read
`skills/task/references/host.md` when opening a request. That file is not in
`task-plugin` on disk, so the request was opened with `gh pr create` the way requests
#1–#3 were. Worth checking that the reference exists upstream.

**Defaults taken from the accepted plan.** Open question 2 of the plan (the wait, what
happens at the limit, and whether fix rounds share `review_rounds`) was not answered
before `planned`. This implementation used the values the plan argued for: 20 minutes,
recorded at the limit, and a separate budget of 2. Change them here if the answer
differs; they are fixed text in `run-factory`, not configuration.
