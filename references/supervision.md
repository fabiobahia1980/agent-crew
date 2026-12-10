# Supervision without polling

The goal: the captain is woken only when something is theirs to decide. Everything else is the
fleet's job.

## Pick the right waiter per task length

| Task length | Waiter | Why |
|---|---|---|
| < 10 min | the `delegate_task` result itself | the tool returns when the children finish |
| 10 min – 2 h | `terminal(background=true, notify=true)` on the build/test | one notification on exit, zero polling |
| hours / days | `cronjob_manage`, hourly check | survives session end, cheap |
| multi-day, user-facing | kanban board | state is inspectable, resumable, and shareable |

Never `sleep` in a loop to babysit. Never poll a transcript file. If you catch yourself writing
"let me wait a bit and check", you have chosen the wrong waiter.

## Cron check-in prompt shape

```
Check task <id>: is the branch fm/<id> ahead of base, does the acceptance command pass,
and is a PR open? Reply with one line: DONE <url> | WORKING | FAILED <reason>.
Do not start new work. Do not fix anything.
```

A cron job that can *act* is a cron job that will act twice. Check-ins report; the first mate acts.

## Escalation taxonomy

- **BLOCKED** — needs a decision with cost, authority, or product impact. State the decision,
  two options, and what waiting costs. One message, not a series.
- **DONE** — deliverable plus a verified handle (PR URL, sha, file path).
- **FAILED** — two attempts failed or acceptance cannot pass as specified. Include the failing
  command and its last lines of output.

Anything else does not wake the captain. "Progress" is not an escalation.

## Durable state

Disk is the fleet's memory, not the chat:

```
~/.hermes/crew/<id>/
  task.md      # the intake record
  report.md    # scout deliverable
  status       # one line: WORKING | DONE <handle> | FAILED <reason> | BLOCKED <decision>
  wt/          # worktree
```

Write `status` at every state change. After a restart, read `crew/*/status` + `git worktree list`
+ `gh pr list` and you know the fleet without replaying the conversation.

## Away mode

When the captain says they are stepping away:

1. Finish intake for everything already requested — do not leave a task half-specified.
2. Convert in-flight supervision to cron or background notify, not an open session.
3. State the policy in one line: what you will do unattended, what you will queue until return.
4. On return: one digest of DONE / BLOCKED / FAILED with handles, plus decisions awaiting them.

## Anti-patterns seen in the wild

- A watcher that wakes on "still running" — pure token burn.
- A cron job with tools enabled that "fixes" a failing test on schedule.
- Supervision claimed but not live: a session says it is watching while no process, cron entry, or
  background job exists. Prove it with `hermes cron list` / `process_manage list`, not prose.
