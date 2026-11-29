---
id: remove-require-sbx
status: done
priority: high
kind: task
branch: task/remove-require-sbx
---

- sbx is not in the scope of dark-factory-plugin.ca

# Implementation Plan

## What is being removed and why

`run-factory` refuses to run unless it can prove it is inside a container
sandbox, and `require_sandbox` (default on) is the only way out. The plugin
therefore ships a policy about the caller's machine, which is not its job: where
the agent runs is chosen by whoever starts it â€” `sbx`, Docker, a cloud agent, or
a deliberate host run. The checks also cannot run at all in a Windows or macOS
host shell, so the fail-closed rule turns every host into a refusal that a config
key exists only to switch off.

What stays is the advice. The documentation keeps saying unattended work belongs
in a container; it stops enforcing it.

## Steps

1. **`plugins/dark-factory/skills/run-factory/SKILL.md`** â€” delete the **Sandbox
   check** step from **Before anything**, so the pre-flight is the clean-tree
   check and reading the backlog. Add one sentence where the step was: unattended
   runs belong in a container, and the caller chooses that, not this skill.
2. **`plugins/dark-factory/.claude-plugin/plugin.json`** â€” remove the
   `require_sandbox` key from `userConfig`. A value left in a user's
   `settings.json` is then an unknown option and is ignored; nothing breaks for
   someone who had set it.
3. **`docs/DarkFactory.md`** â€” the **Why the sandbox is not optional** section
   becomes **Where to run it**: the same argument for a container, minus the
   three shell checks and the fail-closed paragraph, and ending with the plugin
   not policing it. Drop the `require_sandbox` row from the configuration table,
   and the "all inside a sandbox" claim in **Run it unattended** becomes a
   recommendation.
4. **`README.md`** â€” the first **Guardrails** bullet (refuses to run outside a
   container sandbox, fails closed) goes. The sandbox line under **Running it
   unattended** becomes "recommended: inside a container".
5. **The other skill** â€” `factory-status` is read-only and never checked the
   sandbox. Confirm by reading it; no change expected.

## Verification

Markdown and JSON only, so there is nothing to unit test. `plugin.json` parses:

```
Get-Content plugins\dark-factory\.claude-plugin\plugin.json -Raw | ConvertFrom-Json
```

Behaviour is proved by `/dark-factory:run-factory` starting on this Windows host
with no `require_sandbox` set anywhere â€” today that needs the key set to `false`,
and after this change the key should not exist.

## Open questions

1. **Version bump** â€” the plugin is `0.1.0` and this removes a published config
   key. Bump to `0.2.0` in `plugin.json` as part of this task, or leave versioning
   to a separate task?
2. **Keep a warning at run time** â€” the plan removes the check entirely. The
   alternative is one line in the pass report when no container marker is found
   ("running on a host"), informational and never blocking. Worth it, or is the
   documentation enough?
3. **`sbxenv.yaml`** â€” this repository has one. It is a sandbox definition for
   running the factory here, not plugin code, so the plan leaves it alone. Delete
   it instead?

### answers

1. yes
2. no
3. no

Answer 1 was already spent: the plugin was bumped to `0.2.0` by hand before this
task started, to force an installed copy to update. No further bump here.

## AI review

* Round 1 â€” reviewer: `/code-review` (built-in, first in the resolution order),
  run at `low` on `main...task/remove-require-sbx`. 0 findings:
  "Docs-and-config-only change; no runtime logic in the diff." Nothing fixed,
  nothing left out of scope. No second round, because there were no fixes to
  re-review. Note that a reviewer aimed at code correctness has little to say
  about a skill-text diff â€” the human gate is doing the real work here.

## How to review

Nothing is pushed (`create_pull_request: false`), so the work is the branch
`task/remove-require-sbx`, one commit.

1. `git diff main...task/remove-require-sbx -- plugins/dark-factory/skills/run-factory/SKILL.md`
   â€” **Before anything** is now the clean-tree check and reading the backlog, and
   the sentence that replaced the check says where the agent runs is the caller's
   choice. Nothing else in the skill should refer to a sandbox.
2. `git diff main...task/remove-require-sbx -- plugins/dark-factory/.claude-plugin/plugin.json`
   â€” `require_sandbox` gone, three keys left. It parses, and those three are what
   remain:

   ```
   Get-Content plugins\dark-factory\.claude-plugin\plugin.json -Raw | ConvertFrom-Json |
     Select-Object -ExpandProperty userConfig | Get-Member -MemberType NoteProperty
   ```

   Run here: `max_tasks_per_run`, `review_rounds`, `review_skill`.
3. `git diff main...task/remove-require-sbx -- docs/DarkFactory.md README.md` â€”
   **Why the sandbox is not optional** is now **Where to run it** and ends with
   the factory not policing it; the configuration table has three rows; the
   README guardrail bullet is gone.
4. Remaining sandbox mentions are deliberate, all advice or the demo's
   `sbxenv.yaml`:

   ```
   Select-String -Path README.md,docs/DarkFactory.md -Pattern 'require_sandbox|sbx|sandbox'
   ```

   Run here: four lines in `docs/DarkFactory.md`, none in `README.md`, and no
   `require_sandbox` anywhere.

Not run: a pass has not been started with no `require_sandbox` set anywhere, because
this session's user settings still carry `require_sandbox: false` from before the
change. Once the key is gone from the manifest it is simply an unknown option and
is ignored; removing it from `~\.claude\settings.json` is the clean proof.
