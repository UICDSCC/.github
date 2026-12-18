# Contributing to DSCC repositories

1. **Start with an issue.** Use the issue forms (Epic, Feature, Task, Bug, Security/Compliance). Break Features into Task sub-issues.
2. **Branch** from `main` using `type/issue-short-name`, for example `feature/123-redcap-export` or `fix/88-cert-renewal`.
3. **Commit** small, descriptive changes. Reference the issue (`#123`).
4. **Open a pull request** using the template. `Closes #123` links and closes the issue on merge.
5. **Review**: at least one approval; CODEOWNERS approval where defined; all checks must pass.
6. **Merge** with squash merge. Branches are deleted automatically.

## Data rules
- Use synthetic or de-identified test data only.
- Never commit exports, logs, .env files, certificates or credentials.

## Status workflow
New -> Refinement -> Ready -> In Progress -> In QA -> Done (or Removed).
