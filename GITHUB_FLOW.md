# GitHub Flow

Use simple GitHub practices that keep work reviewable and traceable.

## Branches

Use ticket-based branch names when the project has a project key:

```text
<type>/<ticket-id>-<short-title>
```

Examples:

```text
feature/TA-101-create-alarm
fix/TA-102-alarm-timezone
chore/TA-103-update-ci
```

If the project does not use ticket IDs yet, use short branch names like `feature/project-create-api`.

Project key and ticket rules are defined in [github/BRANCH_AND_TICKET_NAMING.md](github/BRANCH_AND_TICKET_NAMING.md).

## Commits

Use simple conventional commits:

```text
feat(TA-101): add alarm creation
fix(TA-102): handle alarm timezone
chore(TA-103): update ci workflow
refactor(TA-104): simplify alarm service
test(TA-105): add alarm creation tests
```

Keep commits focused. Do not mix unrelated work.

## Pull Requests

Every PR should include:

- Context
- What changed
- Verification
- Screenshots or recordings if UI changed
- Known gaps, if any

PR title should include the ticket ID:

```text
TA-101: Create alarm
```

Use [templates/github/pull_request_template.md](templates/github/pull_request_template.md).

## Reviews

Review for:

- Correctness
- Simplicity
- Acceptance criteria
- Test coverage
- Security risks
- Unrelated changes
- Naming and readability

Review comments should be specific and actionable.

## Releases

Before release:

- Relevant tests pass
- Lint passes
- Build passes
- Docker Compose setup works when service dependencies are part of the project
- Environment variables are documented
- Breaking changes are called out
- Deployment steps are known

## GitHub Actions

Each project should have CI for the stack it uses.

For JavaScript and TypeScript projects, CI should usually run:

- Install dependencies
- Lint
- Test
- Build

For projects with service dependencies, CI may also run required services through Docker Compose.

Do not add heavy workflows until the project needs them.

See [github/GITHUB_ACTIONS_BASELINE.md](github/GITHUB_ACTIONS_BASELINE.md).

## Security Automation

Projects should add security automation based on risk:

- Dependabot alerts and updates
- Dependency vulnerability checks
- Secret scanning if available
- CodeQL when useful for the project

See [github/SECURITY_WORKFLOWS.md](github/SECURITY_WORKFLOWS.md).
