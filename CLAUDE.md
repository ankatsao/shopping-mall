## Git

This project follows a Gitflow-based branching strategy. See `CONTRIBUTING.md` for the full workflow.

### Permissions

Claude may perform the following locally without asking:
- Create and switch local branches
- Stage and commit changes

Claude must always ask for explicit confirmation before:
- Any `git push`
- Any merge into `develop`, `main`, `release/*`, or `hotfix/*`
- Deleting any local or remote branch
- Creating or pushing any tag

Claude must never, under any circumstances:
- Push directly to `main`
- Delete any remote branch
- Perform any destructive git operation autonomously