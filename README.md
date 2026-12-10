# agent-crew

A Hermes Agent skill for running a **crew of agents behind one liaison** — the
discipline [firstmate](https://github.com/kunchenguid/firstmate) invented for Claude Code / Grok /
Pi, ported to what Hermes actually has: `delegate_task`, git worktrees, background processes,
cron, the kanban board, and the `no-mistakes` gate.

You talk to one agent. It splits the work, gives every task its own worktree and its own
crewmate, supervises without polling your tokens away, verifies the result, and reports
`DONE · risk · handle` — or escalates the one decision that is genuinely yours.

**This is not a fork of firstmate and shares no code with it.** firstmate is an agent distro (a
cloneable directory of instructions plus a tmux/herdr session backend). This is one skill file
plus three references, designed to load inside Hermes and use Hermes' own primitives. If you run
firstmate itself, use the `firstmate` install skill instead; the two can coexist.

## What it encodes

| Rule | Why it matters |
|---|---|
| One worktree per task (`fm/<id>`) | parallel edits in one checkout collide even when agents behave |
| Structured handoff, never the chat dump | a child starts with empty context; a dump wastes its budget and reproduces your confusion |
| Two task shapes: **ship** / **scout** | "investigate and fix" is two tasks, not one |
| Acceptance test required before dispatch | no test ⇒ the child invents "done" |
| Authority levels `pr` / `gate` / `local` | the crewmate produces the artifact, the first mate applies the merge authority |
| Escalate only `BLOCKED` / `DONE` / `FAILED` | "still working" wakes are token burn |
| Verify the handle before reporting | child summaries are self-reports, not evidence |
| Self-repo boundary | an agent never PRs the tooling it runs on unless told to |

## Install

```bash
mkdir -p ~/.hermes/skills/autonomous-ai-agents
git clone https://github.com/fabiobahia1980/agent-crew \
  ~/.hermes/skills/autonomous-ai-agents/agent-crew
```

Or copy just the skill:

```bash
cp -R agent-crew ~/.hermes/skills/autonomous-ai-agents/
hermes skills list | grep agent-crew
```

## Layout

```
SKILL.md                              # the playbook (contract, dispatch, supervision, reporting)
references/intake-contract.md         # template + worked ship/scout examples
references/supervision.md             # waiters per task length, escalation taxonomy, away mode
references/worktrees-and-authority.md # worktree lifecycle, gates, who may merge
```

## Example

```
> three things: fix the flaky login test in xyz, audit the retry logic, and plan the
> postgres migration. I'm going out, don't bother me unless it's expensive.

[first mate] intake: 3 tasks (2 ship, 1 scout) → 3 worktrees → 3 crewmates
[first mate] supervision: background notify on the test loop, cron at 30m for the rest
...
[t1] DONE   · flaky login test fixed, 3 clean runs · risk low · https://github.com/you/xyz/pull/42
[t2] DONE   · retry audit → 3 findings, 1 needs your call · risk n/a · ~/.hermes/crew/t2/report.md
[t3] BLOCKED · migration needs a maintenance window · options: Sat 02:00 / weekly downtime · waiting costs nothing yet
```

## License

MIT — Fabio Bahia. Inspired by firstmate's crew contract (MIT, kunchenguid).
