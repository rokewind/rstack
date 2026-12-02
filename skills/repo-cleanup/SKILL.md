---
name: repo-cleanup
description: "Clean up a repository's stale worktrees, local and remote branches, PRs and issues without losing work: keep anything active or unique, bundle before deleting, close only with proof. Use for 'clean up worktrees', 'prune branches', 'close stale PRs and issues'."
---

# Repo cleanup

Remove what is finished; keep or archive everything else. Deletion is the last step, after proof the work exists elsewhere. For disk pressure and build caches, use [machine-maintenance](../machine-maintenance/SKILL.md).

Check the git and `gh` identity for the repo before any push, close or comment. Run `git fetch --prune` first so merge checks use fresh refs.

## Worktrees

Classify each worktree: dirty, branch, last commit date, PR state for its branch, and whether HEAD is in the integration branches (`git merge-base --is-ancestor`). Squash merges are not ancestors; use the PR state.

Keep:

- Uncommitted or untracked changes. Report them with `git status --porcelain`; never discard.
- The worktree of an open PR or of the current task.
- Checkouts a scheduled job or another active session uses. Grep launchd, cron and the job scripts for the path, and check `lsof -d cwd`.

Remove the rest with `git worktree remove` (never `--force`), then `git worktree prune`.

## Local branches

Skip branches checked out in a worktree. Delete with `git branch -D` when any holds:

- It is an ancestor of an integration branch.
- Its PR merged.
- `git rev-list --count <branch> --not --remotes` is 0, so every commit is on the remote.

For the rest, the commits exist only here. Archive them, verify, then delete:

```sh
git bundle create ~/archive/local-branches-$(date +%F).bundle <branches...>
git bundle verify ~/archive/local-branches-$(date +%F).bundle
```

## Remote branches

Delete only your own: branches behind your closed PRs (GitHub keeps `refs/pull/N/head`) and your old branches with no PR. Bundle the `refs/remotes/origin/...` refs first, then `git push origin --delete ...`. Leave other people's branches and protected branches alone.

## Pull requests

Close your own PR when its issue is closed, it is superseded, or it conflicts and has been idle. Leave a comment saying why and where the work went. Do not close other people's PRs or bot dependency PRs; list them in the report with the reason they look stale.

## Issues

Close only with proof, gathered read-only first (a subagent works well for hundreds of issues):

- Done: a merged PR with a closing keyword covers the whole scope. "Refs" is partial.
- Superseded or duplicate: name the keeper.
- Obsolete: a past one-off event whose outcome is recorded.

Merges into a non-default branch do not auto-close issues, and the fix is not on the default branch yet. If the issue or its comments say to close when the work reaches the default branch, wait. Do not close issues carried by an open PR, client requests or decisions without explicit resolution.

## Shell pitfalls

- In zsh, never name a loop variable `path`; it overwrites `PATH`.
- zsh does not split unquoted variables. Use `${=var}` or an array.
- Variables set inside a pipeline run in a subshell and are lost.

## Report

Counts before and after for worktrees and branches, what was kept and why, archive paths, PRs closed, PRs and issues that look stale but were left for their owners, and issues that will close once work reaches the default branch.
