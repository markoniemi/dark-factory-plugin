# Audit: what to delete, and how to shorten the skills

A snapshot of commit `8ed9eb0`, taken 2026-11-30 for the `reduce skill size`
task. Part 1 is a `ponytail:ponytail-audit` of the repository. Part 2 answers the
task's second line: how to shorten the skill texts, and whether the `caveman`
plugin is the way to do it.

**What this repo does:** it is a Claude Code plugin with two skills. Both are
markdown instruction files, not programs: `run-factory` tells an agent how to
advance one pass over a `task` backlog, and `factory-status` tells it how to
report that backlog read-only. There is no executable code in the repository, so
a "bug" here is an instruction that is wrong, that contradicts another
instruction, or that no reader can act on.

**Load assumed:** one agent process per pass, running unattended from cron,
`/loop` or a cloud schedule, on a backlog a human edits between passes. The
protocol allows a second agent on the same backlog, so anything that depends on
one process seeing its own earlier writes is judged against two.

**Size today**, which is the cost this task is about — every word of a skill is
read into the model's context each time the skill fires:

| File | Words | Lines |
| :- | -: | -: |
| `docs/DarkFactory.md` | 1894 | 179 |
| `plugins/dark-factory/skills/run-factory/SKILL.md` | 1653 | 146 |
| `README.md` | 289 | 37 |
| `plugins/dark-factory/.claude-plugin/plugin.json` | 229 | 37 |
| `docs/tasks/README.md` | 228 | 25 |
| `plugins/dark-factory/skills/factory-status/SKILL.md` | 206 | 22 |

Only the two `SKILL.md` files and `plugin.json` are loaded by the agent. The
`docs/` files are read by humans, and by the agent only when something sends it
there. So the file to shrink is `run-factory/SKILL.md`, and `DarkFactory.md`
matters because it is where the duplication lives.

## Part 1 — findings

### Must fix

1. **The `pr_host_url` refusal never happens** (`run-factory/SKILL.md:145-149`)
   - **What this is:** `pr_host_url` is a setting naming the host where pull
     requests live. The skill says that when it names a host the tools cannot
     drive — Bitbucket, today — the factory must stop the task at `in_progress`
     and tell a human to open the request by hand.
   - **Problem:** the same file's opening says "When this skill and the protocol
     disagree, the protocol wins". The protocol opens the request from the
     `origin` remote and never looks at `pr_host_url`. So with `origin` on
     github.com and `pr_host_url` set to a Bitbucket URL, the protocol opens a
     GitHub pull request and succeeds, while this section says to refuse. The
     precedence rule settles it against the refusal, so the refusal is text that
     can never run.
   - **Fix:** make the condition one the protocol cannot satisfy instead of one
     it contradicts: refuse only when `origin` itself is a host neither `gh` nor
     `glab` drives. Then `pr_host_url` is not consulted to decide, and the two
     rules stop fighting. Three lines change.
   - **If we skip it:** the feature shipped in 0.4.0 does nothing. Anyone who
     sets `pr_host_url` to a Bitbucket URL expecting a clean stop gets a pull
     request opened on GitHub instead.

2. **`pr_host_url` is told to be both used and never used** (`run-factory/SKILL.md:143-144` and `:161-169`)
   - **What this is:** the "Tracking" bullet says `pr_host_url` is the host the
     factory names when it has to say where a review is waiting and the task
     file has no `pr:` line to quote.
   - **Problem:** `## Report`, twenty lines later, says the URL is "never
     constructed from the remote or from `pr_host_url`", and that a missing
     `pr:` line is reported as a missing request. Those are opposite
     instructions for one situation: `create_pull_request` on, `gh` not
     authenticated, so no `pr:` line was written. One rule says name the
     configured URL, the other forbids it.
   - **Fix:** delete the "Tracking" bullet. `## Report` already covers the case
     correctly, and a URL the host did not write is the thing the file says
     elsewhere it does not want.
   - **If we skip it:** the agent picks whichever rule it read last, so the same
     failure reports differently from one pass to the next.

3. **`factory-status` can report a status that is months stale, and its own rule forbids the fix** (`factory-status/SKILL.md:11-13`)
   - **What this is:** the skill says to read `main`'s copy of each task file
     and nothing else, because `main` is the state.
   - **Problem:** `main` is the state only when `commit_state_changes` is on.
     The protocol permits it off, and then the task file travels with the work
     on the branch and `main`'s copy is stale from `in_progress` until the
     merge. `run-factory` refuses a backlog with the key off; `factory-status`
     has no such pre-flight. Concrete case: a project with
     `commit_state_changes: false` has a task finished and sitting at
     `in_review` on its branch. `/dark-factory:factory-status` reads `main`,
     sees `planned`, and prints it under **Waiting on the factory** — so the
     human is told nothing waits on them while a finished task waits for
     review. The `pr:` line is on the branch too, so the URL is missing as well.
   - **Fix:** give `factory-status` the same pre-flight `run-factory` has: with
     `commit_state_changes: false`, say the state is not on `main` and print
     nothing else. Four lines, and it reuses a rule that already exists.
   - **If we skip it:** the read-only skill is trustworthy for one
     configuration and silently wrong for the other, which is worse than
     refusing.

### Should fix

4. **One stuck task hides the whole backlog, every pass, forever** (`run-factory/SKILL.md:126-127`)
   - **What this is:** a pass takes up to `max_tasks_per_run` tasks in priority
     order and stops the whole pass at the first failing test, failed build or
     git error.
   - **Problem:** the ordering is deterministic — priority, then backlog order —
     so the task that failed is first again on the next pass, and fails again.
     Every later task is unreachable. Nothing the factory may do clears the
     condition: `changes_requested` and `cancelled` are a human's. Concrete
     case: a `high` task whose tests cannot pass blocks five `medium` tasks
     indefinitely, and each pass reports the same failure.
   - **Fix:** after reporting the failure, let the pass continue to the next
     candidate instead of ending, and keep the failed task's own work untouched
     as it is today. The rule that must stay is "do not carry on with *that*
     task"; stopping the other tasks buys nothing when nobody is watching.
     `docs/DarkFactory.md:220-223` acknowledges that a factory can be idle for a
     reason only its log shows, but not that one task can hide the others.
   - **If we skip it:** an unattended factory looks alive and moves nothing, and
     the log repeats one line until somebody reads it.

5. **A resumed `in_progress` task has no checkpoint, so work is redone or skipped** (`run-factory/SKILL.md:46`)
   - **What this is:** the transition table's last row reads
     `in_progress` | "a task left half-done: continue it".
   - **Problem:** nothing says how to tell what half was done. The markers that
     would answer it — `## AI review`, `## How to review` — are written at the
     end, so a task interrupted after the code was committed but before the
     review looks exactly like one interrupted before any code was written.
     Concrete case: a pass dies after committing the implementation; the next
     pass re-reads the plan, implements it again on the same branch, and either
     duplicates the change or writes a second conflicting version of it.
   - **Fix:** make the resume rule read the branch instead of guessing: if the
     branch named in `branch:` exists and has commits not on `main`, the code
     step is done, so continue from the AI review. Two lines, and it uses state
     that already exists.
   - **If we skip it:** interruption is the normal case for unattended work, and
     this is the path that handles it.

6. **Four rules are written in five places, and one copy has already drifted**
   - **What this is:** the same rules appear in `run-factory/SKILL.md`,
     `factory-status/SKILL.md`, `docs/DarkFactory.md`, `README.md` and
     `plugin.json`:

     | Rule | Where it is written |
     | :- | :- |
     | Where a request lives | `run-factory` 132-154, `DarkFactory` 85-111, `factory-status` 28-30, `README` 34-36, `plugin.json` `pr_host_url` |
     | The AI review | `run-factory` 69-107, `DarkFactory` 159-190, `README` 29-30 |
     | Where state lives | `run-factory` 21-34, `factory-status` 11-13, `DarkFactory` 137-157 |
     | What the factory never does | `run-factory` 50-67, `DarkFactory` 129-130, `README` 31-33 |

   - **Problem:** they must change together, and they have not. Findings 1 and 2
     are two copies of the request rule disagreeing inside one file. The branch
     reversal in `a0425c9` had to be applied in four places at once, and its own
     commit message records that a third task's rule "leaves no trace in the
     tree" because the copies cancelled out.
   - **Fix:** pick one home per rule. The skills get the instruction, in the
     fewest words that can be acted on; `DarkFactory.md` gets the reasoning and
     the history; `README.md` gets a pointer, not a summary. Anything that only
     restates the `task` protocol is deleted from the skills outright — the
     skills already defer to the protocol, so a restatement can only drift from
     it, which is finding 1.
   - **If we skip it:** every rule change costs four edits and one of them gets
     missed, which is the failure already in the tree.

7. **Nothing tests the skills, so findings 1, 2 and 6 were invisible**
   - **What this is:** there are no tests and no way to run one. For a plugin
     whose product is instruction text, the equivalent is `claude plugin eval`,
     which runs a skill against cases and checks what it did, and
     `/skill-doctor`, which checks a skill's shape and its trigger description.
   - **Problem:** every defect above is a contradiction between two paragraphs,
     which is exactly what reading one file at a time does not catch. Concrete
     case: the contradiction in finding 2 shipped in `56d14c9` and was bumped to
     0.4.0 without anything reading the two sections together.
   - **Fix:** one eval suite with a case per human gate — a `plan_review` task
     is not implemented, a dirty tree stops the pass, a `commit_state_changes:
     false` backlog is refused, an entry with no `file:` line is still picked
     up. Those four are the rules whose breakage is worst and which have each
     broken once.
   - **If we skip it:** the only test is a human noticing, which is what this
     report is.

8. **A version number does not identify what shipped**
   - **What this is:** `plugin.json` carries the version; the marketplace entry
     in `.claude-plugin/marketplace.json` points at `./plugins/dark-factory`, a
     local path, so installing copies from the working tree rather than from a
     tag.
   - **Problem:** a local path is re-copied into the cache directory for the
     version currently declared, so one version number can serve different text
     over time. Verified on this machine: the cached `0.3.0` and `0.4.0`
     directories are byte-identical to each other and to the working tree, so
     `0.3.0` on disk contains the 0.4.0 feature, and the `factory-status` text
     this session first loaded — which told the agent to read a branch's copy of
     the task file, the rule reverted in `a0425c9` — matches no version now in
     the cache. The bump to 0.4.0 shipped no content change; it existed only to
     make the cache miss.
   - **Fix:** a `CHANGELOG.md` with one entry per version, written in the same
     commit as the bump. It costs three lines a release and makes "which
     version has this rule" answerable without hashing directories.
   - **If we skip it:** debugging a stale cache stays guesswork, and 0.1.0
     through 0.4.0 have no record at all.

### Nice to have

9. **`docs/tasks/Tasks.md` has no trailing newline** (`docs/tasks/Tasks.md`, last line)
   - **What this is:** the last line of the backlog ends without a line break.
   - **Problem:** git reports `\ No newline at end of file` and every future
     entry's diff touches the last existing line as well as adding its own.
   - **Fix:** add the newline once.
   - **If we skip it:** backlog diffs stay one line noisier than they need to be.

10. **A setting that no longer exists is still configured**
    - **What this is:** `~/.claude/settings.json` sets `require_sandbox: false`
      for this plugin.
    - **Problem:** `plugin.json` has no such option — it was removed by the
      `remove-require-sbx` task — so the value is read by nothing. It reads like
      a safety check that is switched off.
    - **Fix:** delete those three lines from the user settings file. It is
      outside this repository, so it is not this task's change to make.
    - **If we skip it:** the next person to read the settings believes a sandbox
      check exists and is disabled.

Nothing else was left out: ten findings is the whole list.

**Not checked:** the audit dimensions that need running code — races, memory
growth, query patterns, speed — do not apply to a repository of markdown and two
JSON manifests, so they were not assessed. No skill was executed against a test
backlog, because there is nothing to execute it with (finding 7).

## Part 2 — how to shorten the skill texts

The cost is `run-factory/SKILL.md`: 1653 words loaded every time the skill fires,
once per pass, and a pass is the unit an unattended factory repeats. Cutting it
is worth real money over a long run. Three levers, in the order they pay:

**1. Delete what restates the protocol.** The skill's second paragraph already
says the protocol holds the statuses and transitions and that the protocol wins
on any disagreement. Every sentence that then re-explains a protocol rule is
pure cost: it cannot add anything, and it can drift — finding 1 is that drift,
and finding 6 is its size. `## Where a request lives` spends 16 of its 23 lines
describing what the protocol does with `origin`, `gh` and `glab`. Two of the
factory's own rules survive in that section, and one of them is wrong.

**2. Turn rationale into rules.** The file explains *why* repeatedly: "Reaching
`planned` is what says a human read the plan, and the pass that wrote the plan is
not the one that clears it"; "because the host wrote it and a guessed URL is
worse than none"; "Judging by the `file:` line instead of the status is what made
a pass do nothing". Each is a sentence of history attached to a one-line rule.
The reasoning is worth keeping — it belongs in `DarkFactory.md`, which is read by
a human once, not by a model every pass.

**3. Prefer tables to prose.** The two shortest, clearest parts of the file are
the transition table and the finding-triage table. `## What the factory never
does` is nineteen lines of bullets that say what six table rows would.

Applied, with no rule lost:

| Section | Lines now | After | How |
| :- | -: | -: | :- |
| Before anything | 18 | 8 | drop the restatement of **Where the state lives**; keep the three checks |
| What the factory may do | 11 | 11 | unchanged — already a table |
| What the factory never does | 19 | 8 | table; rationale to `DarkFactory.md` |
| The AI review | 37 | 22 | keep the resolution order and the triage rule; drop the re-explanation that it is not a status |
| The pass | 20 | 14 | drop the repeat of the pre-flight in the closing line |
| Where a request lives | 23 | 6 | fix findings 1 and 2, then keep only what the factory itself does |
| Report | 22 | 14 | one line per case instead of a paragraph |
| **Total** | **146** | **~85** | about 40% fewer words per pass |

`factory-status/SKILL.md` is already small; it needs the four lines of finding 3,
not a cut.

### Should the `caveman` plugin do it?

No — and the plugin the question is reaching for is not the one it names.

`caveman:caveman` is an output mode: it changes how the assistant writes its
replies, by dropping articles, filler and hedging. It does not touch instruction
files, so it cannot shrink a skill. The plugin's one tool that does rewrite files
is `caveman:compress`, aimed at memory files — `CLAUDE.md`, todo and preference
files — which it overwrites, keeping the original as `FILE.original.md`.

Pointed at a `SKILL.md` it would be the wrong tool twice over:

* **The frontmatter is a trigger, not prose.** A skill's `description:` is the
  text the harness matches to decide whether the skill fires at all. Compressing
  it changes what the skill responds to. That is a behaviour change disguised as
  an edit, and nothing here would measure it (finding 7).
* **These rules are conditional, and compression eats the conditions.** The
  protocol's rules turn on small words: "with the key on … with it off",
  "only ever set by a human", "nothing but untracked files". `caveman`'s own
  guidance says to drop caveman for "multi-step sequences where fragment order
  or omitted conjunctions risk misread" — a state machine specification is that
  case from end to end. Dropping an article is safe; dropping a conjunction in
  "dirty outside `docs/tasks/` stops the pass as it does today" changes the rule.

The measured saving is also the smaller one. Grammar compression might take 15%
of the words while risking every rule in the file. Deleting duplication takes
about 40% and *removes* a class of defect, because a rule written once cannot
disagree with itself.

So: shorten by deleting, not by compressing — and gate it on finding 7's eval
suite, so the next cut can be proved not to have changed what the factory does.
If grammar compression is still wanted after that, it is cheap to try then,
because by then there is something that tells you whether it broke anything.
