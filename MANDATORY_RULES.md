# Mandatory Rules

These rules apply before starting any new project, feature, or agent implementation task.

## Before Starting A Project

- Define the project problem, user, and smallest useful version.
- Complete the project initialization checklist.
- Choose the project key for ticket IDs.
- Create or fill the project profile.
- Define install, Docker Compose, dev, test, lint, build, and type-check commands.
- Add `.env.example` when environment variables are required.
- Use Docker Compose for local service dependencies.
- Add GitHub PR template and baseline CI when the project is ready for PRs.

## Before Starting A Feature

- Issue has context, acceptance criteria, implementation pointers, and verification method.
- Branch starts with ticket ID when the project uses tickets.
- Required docs updates are known.
- Spec-driven development is chosen for complex or risky features.

## Before An Agent Edits Code

- Read README, project profile, and relevant docs.
- Inspect existing code before editing.
- Identify package manager and verification commands.
- Preserve user changes.
- Avoid unrelated rewrites.
- Follow naming, architecture, and security rules.

## Before PR

- Acceptance criteria are satisfied.
- Tests, lint, build, and type check pass where applicable.
- Dependency/security checks run when packages changed.
- Docker Compose setup still works when services changed.
- Docs, specs, ADRs, or API contracts are updated when required.
