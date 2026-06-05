# Agent Instructions

Agents working in this project must follow these rules.

## Before Editing

1. Read README and project profile.
2. Inspect relevant source files.
3. Identify package manager and commands for Docker Compose, dev, test, lint, build, and type check.
4. Understand the issue context, acceptance criteria, implementation pointers, and verification method.

## Rules

- Make the smallest complete change.
- Follow existing project patterns.
- Keep business logic in the correct layer.
- Do not rewrite unrelated code.
- Preserve user changes.
- Use project naming conventions.
- Update docs, specs, ADRs, or API contracts when required.
- Use Docker Compose for service dependencies.

## Verification

Run relevant checks:

- Docker Compose startup when services changed
- Tests
- Lint
- Build
- Type check
- Dependency/security check when packages changed
- Visual/manual checks when needed

If a check cannot be run, explain why.

## Final Response

Include:

- What changed
- Acceptance criteria status
- Files touched
- Verification done
- Known gaps or risks
