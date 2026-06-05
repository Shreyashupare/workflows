# GitHub Security Workflows

Each project should add security automation based on project risk.

## Minimum Recommended Setup

- Dependabot alerts
- Dependabot version updates for package ecosystems used by the project
- CI checks for lint, test, type check, and build
- Secret scanning if available

## JavaScript And TypeScript

Recommended checks:

- `npm audit` or package manager equivalent
- Dependency update checks
- Lockfile review in PRs
- CI build after dependency updates
- Docker image or Compose service review when container files change

## Optional Advanced Checks

Use these when the project needs stronger security coverage:

- CodeQL
- SAST scanning
- Container scanning
- License scanning
- SBOM generation

Do not add heavy checks unless the project can maintain them.

## Docker And Containers

When Docker files are used, review:

- Base image version
- Exposed ports
- Hardcoded secrets
- Mounted volumes
- Running as root when unnecessary
- Unneeded services in Compose

## Dependabot

Use [templates/github/dependabot.yml](../templates/github/dependabot.yml) as a starting point.

## CodeQL

Use [templates/github/codeql.yml](../templates/github/codeql.yml) when the project needs code scanning.
