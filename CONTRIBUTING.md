# Contributing Guide

## Git Branching Strategy

This project follows a **Gitflow-based branching strategy**. Please read this document carefully before contributing.

---

## Branch Overview

| Branch | Purpose |
|---|---|
| `main` | Production-ready code. Always reflects the latest release. |
| `develop` | Integration branch. All features and fixes land here first. |
| `feature/*` | Short-lived branches for new features. |
| `fix/*` | Short-lived branches for bug fixes. |
| `release/*` | Stabilization branch before a production release. |
| `hotfix/*` | Emergency fixes applied directly on top of `main`. |

---

## Feature & Fix Workflow

All new features and bug fixes follow the same flow: branch off `develop`, do the work, rebase, and merge back.

### Step by step

1. Make sure your local `develop` is up to date:
   ```bash
   git checkout develop
   git pull origin develop
   ```

2. Create a new branch with a descriptive name:
   ```bash
   git checkout -b feature/my-feature
   # or
   git checkout -b fix/my-fix
   ```

3. Do the work and commit locally. Write clear, atomic commit messages:
   ```bash
   git add .
   git commit -m "feat: add user authentication flow"
   ```

4. Before merging, sync with remote `develop` and rebase your branch onto it:
   ```bash
   git fetch origin
   git rebase origin/develop
   ```
   Resolve any conflicts that arise during the rebase, then continue:
   ```bash
   git rebase --continue
   ```

5. Fast-forward merge your branch into local `develop`:
   ```bash
   git checkout develop
   git merge --ff-only feature/my-feature
   ```

6. Push `develop` to remote:
   ```bash
   git push origin develop
   ```

> **Why rebase instead of merge?**
> Rebasing keeps the `develop` history linear and avoids noisy merge commits, making `git log` and `git bisect` much more useful.

---

## Release Workflow

Versions follow **Semantic Versioning**: `{major}.{minor}.{patch}`

A release branch is created when a set of features and fixes on `develop` is ready to ship. Only stabilization work happens on this branch — no new features.

### Step by step

1. Create a release branch from `develop`:
   ```bash
   git checkout develop
   git checkout -b release/1.2.0
   ```

2. On the release branch, perform final stabilization work:
   - Bump version numbers
   - Update the changelog
   - Apply last-minute minor fixes if needed
   - **No new features**

3. Merge the release branch into `main`:
   ```bash
   git checkout main
   git merge --no-ff release/1.2.0
   ```

4. Tag the release on `main`:
   ```bash
   git tag -a v1.2.0 -m "Release v1.2.0"
   git push origin main --tags
   ```

5. Merge `main` back into `develop` to carry the version bump and any stabilization commits forward:
   ```bash
   git checkout develop
   git merge --no-ff main
   git push origin develop
   ```

---

## Hotfix Workflow

Used for critical bugs in production that cannot wait for the next regular release cycle.

Hotfixes branch off `main`, not `develop`, and always increment the **patch** version.

### Step by step

1. Branch off `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/1.2.1
   ```

2. Apply the fix and commit:
   ```bash
   git add .
   git commit -m "fix: correct payment calculation rounding error"
   ```

3. Merge back into `main` and tag with an incremented patch version:
   ```bash
   git checkout main
   git merge --no-ff hotfix/1.2.1
   git tag -a v1.2.1 -m "Hotfix v1.2.1"
   git push origin main --tags
   ```

4. Merge `main` back into `develop` to include the hotfix:
   ```bash
   git checkout develop
   git merge --no-ff main
   git push origin develop
   ```

---

## Version Bump Rules

| Change type | What to increment | Example |
|---|---|---|
| Breaking or incompatible changes | `major` → reset minor & patch to 0 | `1.2.3` → `2.0.0` |
| New features (backward-compatible) | `minor` → reset patch to 0 | `1.2.3` → `1.3.0` |
| Bug fixes or hotfixes | `patch` | `1.2.3` → `1.2.4` |

---

## Commit Message Convention

Use the following prefixes to keep the commit history readable:

| Prefix | When to use |
|---|---|
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `chore:` | Maintenance tasks, dependency updates |
| `docs:` | Documentation changes only |
| `refactor:` | Code restructuring without behaviour change |
| `test:` | Adding or updating tests |
| `release:` | Version bump and changelog update |

Example:
```
feat: add OAuth2 login with Google
fix: resolve null pointer in user profile fetch
chore: update dependencies to latest patch versions
```

---

## Quick Reference

```
main
 └── hotfix/x.x.x  →  main (tag) → develop
 
develop
 ├── feature/x      →  develop
 ├── fix/x          →  develop
 └── release/x.x.x  →  main (tag) → develop
```