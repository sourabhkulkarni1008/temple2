# Repository Notes

## Setup Summary

- Remote `origin`: `https://github.com/sourabhkulkarni1008/temple2.git`
- Default branch: `main`

## Commit Conventions

Use short, descriptive commit messages such as:

- `feat:` for new files or functional additions
- `docs:` for documentation updates
- `chore:` for repository maintenance and configuration
- `fix:` for corrections or bug fixes

## Quick Verification

```bash
git remote -v
git log --oneline -n 10
git status
```

## Branching

For larger edits, work on a short-lived branch (for example `feat/topic` or `docs/topic`) and merge into `main` once reviewed.

## Syncing

Run `git fetch origin` and `git pull origin main` before pushing if changes may have been made directly on GitHub.

## History Check

Use `git log --oneline -n 20` to review recent commits.
