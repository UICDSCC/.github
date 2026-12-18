# UIC DSCC organization defaults

This repository provides default community health files, issue forms, the pull request template and starter workflows for every repository in the UICDSCC organization that does not define its own.

**This repository is public so GitHub can apply its defaults. Never add PHI, credentials, IP addresses or internal system details here.**

| Path | Purpose |
|---|---|
| `.github/ISSUE_TEMPLATE/` | Epic, Feature, Task, Bug and Security/Compliance forms aligned to DSCCIT Azure DevOps fields |
| `.github/pull_request_template.md` | Default PR checklist |
| `SECURITY.md`, `CONTRIBUTING.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md` | Community health defaults |
| `workflow-templates/` | Starter CodeQL, PowerShell lint and secret-scan workflows |

For new repositories, start from the private `dscc-repo-template` repository.

## Azure DevOps to GitHub field mapping

| Azure DevOps | GitHub |
|---|---|
| Epic | Issue type **Epic** (parent issue) |
| Feature / User Story | Issue type **Feature** |
| Task | Issue type **Task** (sub-issue) |
| Bug | Issue type **Bug** |
| (new) | Issue type **Security/Compliance** |
| Business Case, Description, Acceptance Criteria | Issue form sections |
| Business Owner | Org issue field **Business Owner** |
| HelpDesk Ticket Number | Org issue field **ServiceDesk Ticket #** |
| Priority 1-4 | Org issue field **Priority** (Urgent/High/Medium/Low) |
| Risk | Org issue field **Risk** |
| Value Area | Org issue field **Value Area** |
| Story Points | Org issue field **Effort** (High/Medium/Low) |
| Area Path / DevOps project | Org issue field **Area** |
| Program | Org issue field **Program** (multi-select) plus `program:` labels |
| Start Date / Finish Date | **Start date** / **Target date** |
| State | Project **Status**: New, Refinement, Ready, In Progress, In QA, Done, Removed |
| Iteration Path | Project **Iteration** field |
| Tags | Labels |
