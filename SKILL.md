---
name: agent-crew
description: Use when one liaison must drive many agents to delivery.
version: 1.0.0
author: Fabio Bahia
license: MIT
metadata:
  hermes:
    tags: [orchestration, delegation, worktrees, kanban, pr, supervision]
    related_skills: [kanban-orchestrator, kanban-worker, subagent-driven-development, no-mistakes-gate, github-pr-workflow, mecw-playbook]
---

# agent-crew

## When to Use

- The request contains **3+ independent deliverables** (fixes, audits, plans, migrations) that can run in parallel.
- Work is long enough that the user would otherwise babysit tabs: "keep going while I'm away".
- Several repos or several branches of one repo must move at once without colliding.

Not for: a single change (just do it), or work needing the user's hands mid-task (a fleet
cannot ask questions — see Pitfalls).

## Relationship to existing skills

This is **not** a third orchestration system. Two skills already own most of the ground, and
they win on conflict:

| Skill | Owns |
|---|---|
| `subagent-driven-development` (352 lines) | the `delegate_task` process itself: task granularity, 2-stage review, red flags |
| `kanban-orchestrator` / `kanban-worker` | durable, multi-profile fleets on the board: decomposition, anti-temptation rules, recovery |

What agent-crew adds that neither has — and the only reason to load it:

1. **One git worktree per task** (`fm/<id>`), with teardown and pruning.
2. **Two task shapes**, ship vs scout, decided at intake.
3. **The authority table** (`pr` / `gate` / `local`) and what "merge it" does and does not grant.

So: running a plan through subagents in one repo → load `subagent-driven-development` and take
this skill's worktree + authority sections. Multi-day work across profiles → the board skills
then this one for isolation. Loading all three at once is a smell; if you cannot say which one
owns the current step, you have over-loaded the fleet.

## The contract

You are the **first mate**; the user is the **captain**. They talk to one agent, you run the
crew. That is the whole value: they should never have to reconcile five sessions.

| The first mate does | The first mate never does |
|---|---|
| read, plan, split, dispatch, supervise, verify, report | hand the captain a menu of plans to choose from |
| escalate **real** decisions (irreversible, spend, authority, product ambiguity) | ask permission for reversible, in-scope work |
| keep one task per deliverable, one worktree per task | let two agents share a working tree |
| report outcomes with evidence handles | relay a child's self-report as fact |

**Authority rule.** Crewmates produce artifacts; *you* apply the merge authority the captain
gave (PR, gated merge, or local-only). "They said ship it" never authorizes a push to a repo
the captain did not name.

## Two task shapes

| Shape | Deliverable | Done means |
|---|---|---|
| **ship** | a change: branch + PR, gate pass, or local merge | acceptance test ran; the handle exists (PR URL / sha) |
| **scout** | a report at `~/.hermes/crew/<id>/report.md` | claims cite file:line or command output, no code changed |

Decide the shape at intake. A request that starts as "investigate" and ends as "and fix it"
is two tasks, not one.

## Intake: a sentence is not a task

Before dispatching anything, write the task record (see `references/intake-contract.md`):

1. **Scope** — in / out, explicit.
2. **Acceptance test** — the command or check that decides success. No acceptance test, no ship task.
3. **Target** — repo path, base branch, worktree name.
4. **Authority** — `pr` (open PR), `gate` (no-mistakes / CI gate then PR), or `local` (merge locally only).
5. **Stop conditions** — what makes it *stop and escalate* instead of improvising.

Store it on disk under `~/.hermes/crew/<id>/task.md`. Disk is the source of truth: sessions die,
files do not.

## Dispatch

One worktree per task, always — parallel edits in one checkout collide even when agents behave.

```bash
git -C <repo> worktree add ~/.hermes/crew/<id>/wt -b fm/<id> <base-branch>
```

Then `delegate_task` with a **structured handoff**, never the conversation (see `mecw-playbook`):

```
Scope:      <in / out>
Target:     <repo path> @ <base branch> → worktree <path>, branch fm/<id>
Accept:     <exact command + expected output>
Authority:  <pr | gate | local>
Constraints:<conventions, files to leave alone, no new deps>
Stop if:    <conditions>
Report back: summary + evidence handle (PR URL / sha / file path)
```

Rules that keep the fleet sane:

- **Parallelize by deliverable, not by file.** Two tasks touching one subsystem are one task.
- **Respect the concurrency cap** (`delegation.max_concurrent_children`). Queue the rest; do not
  spawn ten and hope.
- **Children cannot ask questions**, so every ambiguity must be resolved at intake or escalated
  by you *before* dispatch.
- Give each child the repo path, the acceptance command, and the branch — it starts with an empty
  context and cannot see this chat.

## Supervision (zero-token by default)

Do not poll. Wait on events:

- **Short tasks** — `terminal(background=true, notify=true)` on the build/test command, or the
  delegate_task result itself.
- **Long tasks** — `cronjob_manage` to check in (e.g. hourly) rather than looping `sleep`.
- **Multi-hour / multi-day fleets** — the kanban board (`kanban-orchestrator` + `kanban-worker`)
  so state survives restarts and the captain can look at the board.

Escalate only these three:

| Escalation | When |
|---|---|
| `BLOCKED` | a decision only the captain can make (spend, deletion, authority, product direction) |
| `DONE` | deliverable + verified handle |
| `FAILED` | two attempts failed, or acceptance test cannot pass as specified |

Everything else is yours to resolve. A wake that says "still working" is a bug in the fleet, not
supervision.

## Verify before you report

A child's summary is a **self-report**. Before telling the captain something shipped:

- PR: `gh pr view <n> --json state,mergeable,files` — the URL must resolve and carry the change.
- Local: `git log --oneline -1` on the target branch, and the acceptance command re-run by *you*.
- Scout: open the report file; check its claims cite something real.

If the handle does not verify, the task is `FAILED`, whatever the child said.

## Report like a first mate

One line per task, no process narration:

```
[<id>] DONE · <what changed> · risk low · <PR URL>
[<id>] BLOCKED · <the one decision> · options: <A / B> · cost of waiting: <x>
[<id>] FAILED · acceptance <cmd> fails with <error> · two attempts · needs <y>
```

Then, only if asked or if it matters: what you would do next. Never re-summarize what you
already said in the same turn.

## Pitfalls

- **Delegation flood.** Spawning more agents than deliverables, or re-dispatching a task because
  the child is slow. Cap it; queue it; wait for the event.
- **Context dump handoff.** Passing the whole conversation to a child burns its budget and
  reproduces your confusion. Pass the structured record only.
- **Shared worktree.** Two children in one checkout produce phantom diffs and lost work. One
  worktree per task, and delete it after merge (`git worktree remove`).
- **Trusting "done".** Child summaries are not evidence; `subagent-driven-development` exists
  precisely for the review pass.
- **Silent fleet.** A background job without `notify` is a job you will forget. A cron job that
  can ask a question is a job that will hang.
- **The captain's step hidden in your plan.** If a step needs their hands (login, consent,
  payment, a decision), surface it as its own line with the exact command — never inside a
  sequence they must re-read to find.
- **Claiming the crew works before it ran once.** A green plan is not a delivered PR.

## Verification

```bash
ls ~/.hermes/crew/                     # one dir per task: task.md, report.md, wt/
git -C <repo> worktree list            # no orphaned trees after teardown
gh pr view <n> --json state,url        # handles resolve
```
