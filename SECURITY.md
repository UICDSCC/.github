# Security policy

## Reporting a vulnerability or suspected incident

Do **not** open a GitHub issue, discussion or pull request for a vulnerability, exposed secret or suspected PHI exposure.

- Use GitHub **private vulnerability reporting** on the affected repository, or
- Contact the DSCC Information Systems, Security and Compliance team directly.

Suspected PHI exposure must also be reported under the UIC and DSCC incident response procedures.

## Expectations for all repositories

- PHI and participant data never enter source control, issues, pull requests, Actions logs or artifacts.
- Secrets live in GitHub Actions secrets, Azure Key Vault or approved stores; never in code.
- Secret scanning push protection, Dependabot and code scanning stay enabled.
- Exposed credentials are rotated immediately, even if the commit is removed.
