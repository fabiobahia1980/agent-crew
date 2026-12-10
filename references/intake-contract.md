# Intake contract

A task is dispatchable only when this file can be written without guessing. Anything you fill
with "TBD" is what the child will invent.

## Template

```markdown
# <id> — <one-line outcome>
shape: ship | scout
authority: pr | gate | local
repo: /abs/path
base: main
branch: fm/<id>
worktree: ~/.hermes/crew/<id>/wt

## Scope
in:  - ...
out: - ... (files/subsystems to leave alone)

## Acceptance
command: <exact command>
expected: <exit code, output line, or test name>

## Constraints
- conventions: <linter, style, existing patterns to follow>
- no new dependencies unless <condition>
- do not touch: <paths>

## Stop and escalate if
- acceptance cannot pass within <N> attempts
- the change needs a decision with cost/authority implications
- the repo is not on the expected base
```

## Worked example (ship)

```markdown
# t1 — flaky login test fixed
shape: ship  authority: gate  repo: ~/Projects/xyz  base: main  branch: fm/t1
Scope in: tests/test_login.py, app/auth/session.py
out: migrations, package.json
Acceptance: pytest tests/test_login.py -q  → 0 failed, run 3x
Constraints: no new deps; keep existing fixture style
Stop if: needs a schema change; 2 failed attempts
```

## Worked example (scout)

```markdown
# t2 — audit the retry logic
shape: scout  authority: none
Acceptance: ~/.hermes/crew/t2/report.md exists, every claim cites file:line
Scope in: app/net/retry.py, app/net/client.py
out: any code change (report only)
Stop if: findings require live credentials
```

## Splitting heuristics

- Split by **deliverable** ("flaky test fixed", "audit done"), never by file ("edit A.py", "edit B.py").
- A scout that produces a decision list becomes N ship tasks — do not let one child both
  investigate and implement unless the scope is tiny.
- If two tasks would touch the same function, merge them.
- 4–6 parallel tasks is the practical ceiling before supervision costs exceed the gain.

## The task record is the resume point

After a restart, `~/.hermes/crew/*/task.md` plus
`git worktree list` plus the PR state reconstruct the whole fleet. If a task cannot be
recovered from those three, the record is incomplete.
