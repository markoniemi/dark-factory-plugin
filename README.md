# dark-factory

A plugin that runs the [`task`](https://github.com/markoniemi/task-plugin) plugin's
backlog unattended. Humans keep the gates the task protocol already reserves for
them (`draft` → `planning`/`planned`, `plan_review` → `planned`, `in_review` →
`approved`, `cancelled`); the factory does every other transition.

| Skill | Does |
| :- | :- |
| `/dark-factory:run-factory [task]` | One pass: advances agent-owned transitions, stops at human gates and at the first failure. With a task name, that one task only |
| `/dark-factory:factory-status` | Read-only: what is waiting on the factory, what on a human |

Full reference: [docs/DarkFactory.md](docs/DarkFactory.md) — who owns which
transition, configuration, the three unattended triggers, and what the factory
does not solve.

## Install

Requires the `task` plugin.

```
/plugin marketplace add markoniemi/dark-factory-plugin
/plugin install dark-factory@dark-factory-plugin
```

## Guardrails

* At most one model task per pass (a plan or an implementation), plus housekeeping:
  landing merged and approved tasks. Stops at first failure.
* Reviews its own diff before `in_review` (`review_skill`, `review_rounds`) and
  records what it fixed and what it left.
* Never sets `planned`, `approved` or `cancelled`, never leaves `draft`, never
  merges a pull request. The plan it writes stops at `plan_review` for you.
* Reads the state on `main` only — a branch carries work, not status.
* Never opens a pull request itself: the protocol does that from `origin`. Both
  skills quote the `pr:` line the host wrote rather than guessing a URL.
* Required: `commit_state_changes: true` in `Tasks.md`, which keeps the state on
  `main`. Recommended: `create_branch: true` and `create_pull_request: true`.

## Running it unattended

Best inside a container — recommended, not enforced:

* Interactive: `/loop 30m /dark-factory:run-factory`
* Headless: `claude -p "/dark-factory:run-factory"` from cron or a shell loop
* Cloud: `/schedule` a recurring agent running `/dark-factory:run-factory`

## License

MIT
