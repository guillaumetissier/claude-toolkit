---
name: git-workflow
description: My Git and release cycle (branches, CHANGELOG, push, review, merge, tag). Use before starting any change, before committing or pushing, and when I say a branch was merged.
---

# Git workflow

Packages are published: a wrong merge or tag hits users directly.

## Per change
- Start from an up-to-date `main`, on a new branch: `feature/xxx` (new feature), `bug/xxx` (bug fix), `chore/xxx` (docs, CI, tooling).
- Add the `CHANGELOG.md` entry on the branch (see `semver-changelog`).
- Push the branch, then stop: I review the push and merge into `main` myself. Never merge for me.

## After my merge
1. `git checkout main` and `git pull`.
2. Delete the merged branch locally: `git branch -d <branch>`.
3. If the change has a version: create the annotated tag (`git tag -a vX.Y.Z`, existing format, matching the CHANGELOG) and push it.

Finish this cycle before starting the next task.
