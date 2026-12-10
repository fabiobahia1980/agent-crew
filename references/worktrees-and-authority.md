# Worktrees, gates, and who may merge

## One worktree per task

```bash
repo=~/Projects/xyz
id=t1
git -C "$repo" fetch origin
# base must be current, or the child works against a stale tree
git -C "$repo" worktree add ~/.hermes/crew/$id/wt -b fm/$id origin/main
```

Rules:

- Branch prefix `fm/` makes fleet branches identifiable and prunable
  (`git branch --list 'fm/*'`).
- Never reuse a worktree between tasks; leftover `node_modules`/build caches hide dependency
  changes and stale files make phantom diffs.
- Teardown after merge: `git -C "$repo" worktree remove ~/.hermes/crew/$id/wt` then prune
  merged `fm/*` branches. Verify with `git worktree list` — orphans are how disk fills up.
- If the child reports it cannot push: check remotes in the worktree
  (`git -C wt remote -v`) before assuming credentials.

## Three authority levels

| Level | Crewmate may | First mate then |
|---|---|---|
| `pr` | commit + push branch + open PR | report the URL; never merge |
| `gate` | same, but run the gate first (`no-mistakes-gate` / CI) | confirm gate state, then report |
| `local` | commit on `fm/<id>` only | fast-forward base locally, no remote writes |

Default to `pr`. `local` exists for repos the captain does not want networked; `gate` exists
where a reviewer bot or CI must approve before a human sees it.

## Merge is a captain decision unless delegated once

- "Merge it" applies to the task in front of you, not to the fleet forever.
- A blanket autonomy token (`+yolo`) must be granted explicitly for a scope (repo, task class) and
  recorded in `~/.hermes/crew/policy.md`. Re-read it each turn; do not infer it.
- Self-repo boundary: an agent does not open PRs, issues, or comments against the tooling repos it
  runs on (Hermes itself, the distro, its plugins) unless the captain names that repo as the target.

## What the first mate may touch directly

Read-only by default over the captain's projects. Direct writes only for:

- the fleet's own state (`~/.hermes/crew/**`),
- a task record correction,
- teardown and branch pruning after a verified merge.

Everything else is a crewmate's work behind the authority above — that separation is what makes
parallelism safe.

## Verification commands worth memorizing

```bash
git -C "$repo" worktree list
git -C "$repo" log --oneline origin/main..fm/$id
git -C "$repo" diff --stat origin/main...fm/$id
gh pr view $id --json state,mergeable,statusCheckRollup,url
```
