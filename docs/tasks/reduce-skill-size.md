---
id: reduce-skill-size
status: in_review
priority: high
kind: task
branch: task/reduce-skill-size
---

pr: https://github.com/markoniemi/dark-factory-plugin/pull/1

- run ponytail plugin on code, write a report
- add to report how to shorten skill texts, use caveman plugin?

`planned` with no `# Implementation Plan` section, so planning was waived and
this went straight to the work.

## AI review

* Round 1 — reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...task/reduce-skill-size`. 0 findings: "Diff adds only a
  docs file (no code)." Nothing fixed, nothing left out of scope. No second
  round, because there were no fixes to re-review.

Not a review finding, but recorded because it was a real defect in the
deliverable: verifying the report's own `file:line` citations against the files
found four that had drifted — the two `pr_host_url` bullets, the `## The AI
review` heading, and a `Tasks.md` line number that moves every time an entry is
added. Fixed in `a53e87f`; the last one now names the end of the file instead of
a number that rots.

## How to review

The work is one file, `docs/SkillSize.md`, on the branch
`task/reduce-skill-size` in two commits. It is a report: no skill text, no
configuration and no documented behaviour changed, so nothing in the plugin
behaves differently after this task.

1. Read the report top to bottom — `docs/SkillSize.md` on the branch, or the
   pull request. It has two parts, matching the two lines of this task: a
   `ponytail:ponytail-audit` of the repository, then the answer on shortening
   the skill texts.
2. Check the three **Must fix** findings, because they are the ones that claim
   the plugin is currently wrong. Each cites two places that contradict each
   other, so each is checkable by reading those two places:

   ```
   git show main:plugins/dark-factory/skills/run-factory/SKILL.md | Select-Object -Index (12..15 + 142..148 + 160..168)
   ```

   Finding 1 is the one that matters most: the file's own "the protocol wins"
   line hands the decision to the protocol, which never reads `pr_host_url`, so
   the refusal path added in 0.4.0 cannot run. If that reading is right, the
   feature landed last week does nothing.
3. Check finding 8, which is the only one proved by running something rather
   than by reading:

   ```
   $d="$env:USERPROFILE\.claude\plugins\cache\dark-factory-plugin\dark-factory"
   (Get-FileHash "$d\0.3.0\skills\run-factory\SKILL.md" -Algorithm MD5).Hash
   (Get-FileHash "$d\0.4.0\skills\run-factory\SKILL.md" -Algorithm MD5).Hash
   ```

   Both print `003336A380FA729D4041DD7B33EC3FA9`, so the two cached versions
   are the same bytes and `0.3.0` on disk holds the 0.4.0 feature.
4. Judge the Part 2 recommendation, which is the task's actual question. It says
   shorten by deleting duplication, not by compressing grammar, and it says no
   to the `caveman` plugin with two reasons: a skill's `description:` is the
   harness's trigger text, and these rules turn on conjunctions that
   compression drops. The 146 → ~85 line table is an estimate per section, not
   a measured cut.

**Not run.** No cut was made — this task writes the plan for one, and the
sections it proposes to shorten are untouched. No eval suite exists to prove a
future cut safe, which is finding 7 and the reason finding 1 reached a release.
Of the ten findings, nine are reached by reading and one by hashing two
directories; none was reproduced by running a pass against a test backlog,
because there is nothing in the repository to run one with.

The report is a dated snapshot of commit `8ed9eb0` and is deliberately not
linked from `README.md` or `docs/DarkFactory.md`, which hold living reference
material.
