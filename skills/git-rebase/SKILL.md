---
name: git-rebase
description: Always use Git rebase when synchronizing branches, updating a feature or pull request branch with upstream changes, or resolving Git branch conflicts, even when the user does not mention rebase.
---

# Synchronize branches with Git rebase

Always synchronize branches with `git rebase`. Never use `git merge`, plain `git pull`, or a PR action that merges the base into the feature branch. If rebase fails, diagnose the failure. Never fall back to a merge, even temporarily. This rule covers branch updates and conflict resolution. It does not restrict an explicitly requested final PR merge.

## Check the branch and base

Start with `git status`. If the requested rebase is already in progress, check the current step and remaining todo list before resuming. If a step would create a merge commit, leave the rebase paused and explain the blocker. If a separate merge or unrelated operation is underway, preserve the user's work and do not finish or abort it without authorization.

Identify the feature branch, its push remote, and the intended base from the request or PR metadata. A feature branch's tracking branch may differ from its PR base. Preserve uncommitted work and record the original local commit ID as `<old-tip>` before rewriting history.

For a remote base, run `git fetch <remote>` and use the fetched remote-tracking ref. Inspect any merge commits unique to the feature branch for changes that need to survive the rebase.

For a published branch, record the remote feature branch's commit ID as `<expected-tip>` before rebasing. Use `git ls-remote --heads <push-remote> refs/heads/<branch>` and check that the local history includes the remote work. Investigate any divergence before proceeding.

With the feature branch checked out, run `git rebase --no-rebase-merges --no-update-refs <base>`. These flags prevent Git from recreating merges or moving other local branches, including backups. Preserve commit messages and authorship. Honor the repository's signing settings and follow `git-gpg-signing` when signing rewritten commits with GPG.

## Resolve conflicts one commit at a time

1. Inspect `git status`, `git rebase --show-current-patch`, and the conflicting hunks. During rebase, `ours` is the base plus commits already replayed. `theirs` is the commit being replayed.
2. Preserve the intent of both changes. Avoid accepting an entire side blindly. Stage only resolved paths with `git add -- <paths>` or `git rm -- <paths>` for intended deletions.
3. Review `git diff --cached` and run `git rebase --continue`. Repeat for each conflict. Use `git rebase --skip` only after verifying the full change is already present or the user explicitly wants it dropped.

If a decision requires user input, leave the rebase paused and explain the conflicting changes.

## Verify the result

Check `git status` and confirm `git merge-base --is-ancestor <base> HEAD` succeeds. Expect no commits from `git log --merges <base>..HEAD`.

Compare the patch series with `git range-diff <base>..<old-tip> <base>..HEAD` when applicable. Check changes made only in merge commits separately, since the default range diff omits merges. If the base was already an ancestor of `<old-tip>`, expect `git diff --exit-code <old-tip> HEAD` to be clean unless changes were intentional. Investigate discrepancies and run relevant tests.

## Push only when authorized

For an authorized rewrite of a published branch, use `git push --force-with-lease=refs/heads/<branch>:<expected-tip> <push-remote> HEAD:refs/heads/<branch>` with the remote commit ID recorded before rebasing.

If the lease fails, stop and inspect the remote changes. Never refresh the expected tip just to retry, or use plain `--force`.
