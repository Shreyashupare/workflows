# Agent Rules

These rules apply to AI agents and coding assistants working inside any project.

## Before Editing

1. Read the project README and project profile.
2. Inspect relevant source files before changing code.
3. Identify the framework, package manager, Docker Compose command, test command, lint command, and build command.
4. Understand the issue context, acceptance criteria, implementation pointers, and verification method.
5. Check whether the task requires spec-driven development or docs updates.

## While Editing

- Make the smallest useful change.
- Follow existing project patterns.
- Do not rewrite unrelated code.
- Do not invent architecture if existing structure is clear.
- Prefer simple, readable code.
- Keep business logic out of controllers, routes, and UI handlers where practical.
- Preserve user changes.
- Do not remove tests unless the issue explicitly requires it.
- Use project naming conventions for files, classes, functions, constants, branches, commits, and PRs.
- Update ADRs, API specs, or completed feature specs when the change requires it.
- Use Docker Compose for local service dependencies.

## Verification

Run the checks relevant to the change:

- Tests
- Lint
- Build
- Type check
- Docker Compose startup when service dependencies changed
- Dependency vulnerability check when packages changed
- Visual checks for UI changes
- Manual API or workflow checks when automation is not enough

If a check cannot be run, explain why.

## Final Response

Every final response should include:

- What changed
- Files touched
- Verification done
- Known gaps or risks

Keep the response short and factual.

Detailed workflow: [agents/AGENT_WORKFLOW.md](agents/AGENT_WORKFLOW.md).

Reusable prompts: [agent-skills/README.md](agent-skills/README.md).
