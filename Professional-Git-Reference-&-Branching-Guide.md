# Professional Git Reference & Branching Guide

This document is a concise, practical guide to Git commands, branching models (dev, staging, release, feature, hotfix), and real-world multi-user scenarios. It includes command examples, troubleshooting steps (including the `cannot lock ref` error), and recommended best practices for teams and release workflows.

## Areas & Concepts
- **Working Directory (work area):** your checked-out files.
- **Staging Area (index):** files prepared with `git add`.
- **Local Repository (.git):** commits, refs, hooks.
- **Remote Repository (origin):** shared server (GitHub/GitLab).

## Branch Types & Naming Conventions
- `main` or `master`: production-ready code; protected.
- `develop` or `dev`: integration branch for completed features.
- `feature/<ticket>-short-desc`: new feature work (short-lived).
- `release/<version>`: stabilize a release, QA and fixes.
- `hotfix/<ticket>-short-desc`: urgent fixes applied to `main`.
- `chore/`, `bugfix/`, `test/` as needed.

Naming examples:
- `feature/VCE-31759-adhoc-payments`
- `release/1.2.0`
- `hotfix/VCE-40000-prod-nullpointer`

## Common Commands (quick reference)
- Initialize a repo: `git init`
- Clone remote: `git clone <url>`
- Configure identity: `git config user.name "Name"` / `git config user.email "you@example.com"`
- View status: `git status`
- Stage files: `git add <path>` (or `.`)
- Commit: `git commit -m "message"`
- Amend last commit message or contents: `git commit --amend -m "New message"`
- View log: `git log --oneline --graph --decorate`
- Show file history (follow renames): `git log --follow -- <file-path>`
- Create branch: `git branch <name>` or `git switch -c <name>`
- List branches: `git branch -a`
- Switch branch: `git checkout <branch>` or `git switch <branch>`
- Merge branch: `git merge <branch>` (or `--no-ff` / `--squash`)
- Rebase: `git rebase <branch>`
- Push: `git push origin <branch>`
- Pull (fetch+merge): `git pull` or `git pull --rebase`
- Fetch: `git fetch origin`
- Show diffs: `git diff` / `git diff --staged`
- Hard reset local branch to commit: `git reset --hard <sha>`
- Soft reset (keep changes staged): `git reset --soft <sha>`
- Revert a commit (safe for pushed commits): `git revert <sha>`
- Cherry-pick a commit: `git cherry-pick <sha>`
- Stash: `git stash push -m "wip"` / `git stash list`
- Apply stash (preserve stash): `git stash apply [--index] [<stash>]`
- Apply and drop stash: `git stash pop`
- Checkout a specific file from another branch: `git checkout <branch> -- <file_path>`
- Checkout a specific file from a stash: `git checkout stash@{<index>} -- <file_path>`

## Examples & Explanations

1) Create a feature, work, push, and open PR:

```
git checkout -b feature/VCE-31759-adhoc-payments
# edit files
git add src/payments/*
git commit -m "VCE-31759 - add adhoc payments support"
git push -u origin HEAD
```

2) Keep a feature branch up-to-date with `develop` (two options):
- Merge: `git.fetch origin && git merge origin/develop` (creates a merge commit)
- Rebase: `git fetch origin && git rebase origin/develop` (cleaner linear history)

3) Change the last commit message after pushing (preferred safe push):

```
git commit --amend -m "Corrected commit message"
# Push using safer force: --force-with-lease
git push --force-with-lease origin feature/VCE-31759-adhoc-payments
```

4) Revert vs Reset when commit already pushed:
- To remove a pushed commit safely for everyone: `git revert <sha>` (creates a new commit that undoes changes).
- To move your local branch pointer (dangerous on shared branches): `git reset --hard <sha>` then `git push --force-with-lease` (coordinate with team).

5) Restore a specific file from stash index 5:

```
git checkout stash@{5} -- path/to/file.js
```

6) Retrieve a file as it was in a previous commit:

```
git checkout <commit-sha> -- path/to/file.js
# or export it without changing HEAD:
git show <commit-sha>:path/to/file.js > path/to/file.js
```

## Troubleshooting: `cannot lock ref 'refs/remotes/origin/...': is at <sha> but expected <sha>`
This means the remote branch was force-pushed and your local refs are out-of-sync. Steps:

1) Refresh remote refs safely:

```
git fetch --all --prune
git remote prune origin
```

2) If the stale ref persists, remove the problematic reference locally (use with care):

```
rm -f .git/refs/remotes/origin/PL/Feature/VCE-31759-Adhoc_Payments_reference_override
git fetch origin
```

3) Safer alternative to deleting refs: reclone the repository if unsure.

Always prefer `git fetch --all --prune` and `--force-with-lease` when coordinating force pushes.

## Renaming a Local Branch and Reconnecting to Remote

```
git branch -m OLD-BRANCH-NAME NEW-BRANCH-NAME
git fetch origin
git branch -u origin/NEW-BRANCH-NAME NEW-BRANCH-NAME
git remote set-head origin -a
```

To push renamed branch to remote:

```
git push origin NEW-BRANCH-NAME
git push origin --delete OLD-BRANCH-NAME  # if you want to remove old remote ref
```

## SourceTree / GUI forced checkout scenario
To force checkout a remote branch while avoiding untracked files block:

```
git checkout -f origin/release/pl/rc-s149.1
# then create a local tracking branch if needed:
git checkout -b release/pl/rc-s149.1 --track origin/release/pl/rc-s149.1
```

## Multi-user Scenarios & Recommended Commands

Scenario A — Multiple developers on different features:
- Each developer creates `feature/<ticket>` branches.
- Before you start each day: `git fetch origin && git switch develop && git pull --rebase`.
- Work locally, commit frequently (small atomic commits).
- Rebase your feature branch onto `develop` before opening PR:

```
git fetch origin
git switch feature/VCE-31759-adhoc-payments
git rebase origin/develop
# resolve conflicts, git rebase --continue
git push --force-with-lease origin feature/VCE-31759-adhoc-payments
```

Scenario B — Release flow with QA and staging:
- When `develop` is stable, create `release/x.y.z`.
- Perform final testing on the `release` branch and make only bugfix commits.
- Merge `release/x.y.z` into `main` (or `master`) and tag `vX.Y.Z`.
- Merge `release/x.y.z` back into `develop` to keep fixes.

Commands snippet:

```
git checkout -b release/1.2.0 develop
# QA fixes
git commit -m "Fix: release 1.2.0 - minor fix"
git checkout main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin main --tags
git checkout develop
git merge --no-ff release/1.2.0
```

Scenario C — Emergency hotfix:

```
git checkout -b hotfix/VCE-40000-prod-fix main
# fix, test, commit
git commit -m "Hotfix VCE-40000 - fix NPE"
git checkout main
git merge --no-ff hotfix/VCE-40000-prod-fix
git tag v1.2.1
git push origin main --tags
# merge back to develop
git checkout develop
git merge --no-ff hotfix/VCE-40000-prod-fix
```

## Conflict Resolution Workflow
1) `git pull --rebase` to bring remote changes onto your local commits.
2) If conflicts occur, open files, resolve, then `git add <file>` and `git rebase --continue`.
3) If merge-based flow: `git merge <branch>` -> resolve -> `git add` -> `git commit`.

## Good Practices & Policies (Architect-level recommendations)
- Protect `main`/`master` and `release/*` with branch protection rules; require PR reviews and CI passing builds.
- Use `--force-with-lease` instead of `--force` when updating pushed branches.
- Prefer small, focused pull requests and descriptive commit messages (ticket IDs).
- Use `git log --oneline --graph --decorate` to inspect history before pushing large changes.
- Avoid rewriting history on shared branches; if you must, coordinate with the team.
- Configure `.gitattributes` and `.gitignore` to avoid platform-specific issues.

## Useful Tips & Commands
- Delete local branch: `git branch -d <branch>` (safe) or `git branch -D <branch>` (force).
- Delete remote branch: `git push origin --delete <branch>`.
- Show remote branches and their last commits: `git branch -r -v`.
- Prune stale remote-tracking branches: `git remote prune origin`.

## Quick Recovery Recipes
- Undo last commit but keep changes: `git reset --soft HEAD~1`.
- Undo last commit and discard changes: `git reset --hard HEAD~1`.
- Revert a public commit: `git revert <sha>`.

## Final Notes
This guide is intended as an actionable reference for daily use and for establishing team policies. If you want, I can:
- Add short scripts for common flows (feature, release, hotfix).
- Create a checklist for PRs and releases.
- Convert parts into a printable cheat-sheet.

---
Generated: professional Git guide for team workflows and troubleshooting.
