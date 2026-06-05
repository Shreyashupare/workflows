# Checklists

Use these checklists to keep work consistent without adding process overhead.

## Before Coding

- Issue has context.
- Acceptance criteria are observable.
- Implementation pointers are provided.
- Verification method is defined.
- Existing code patterns are understood.
- Required commands are known.
- Docker Compose services are known when the task depends on local infrastructure.

## Before Commit

- Changes are scoped to the task.
- No unrelated files were changed.
- Important behavior is tested.
- Relevant tests pass.
- Lint and build pass where applicable.
- Secrets or sensitive data were not committed.
- Docker Compose still works when service configuration changed.

## Before PR

- PR explains the context.
- PR explains what changed.
- Acceptance criteria are satisfied.
- Verification steps are included.
- UI changes include screenshots or visual verification.
- Known gaps are documented.
- Docker Compose verification is included when services changed.

## Before Release

- Tests pass.
- Lint passes.
- Build passes.
- Required environment variables are documented.
- Deployment or rollback steps are known.
- Breaking changes are clearly called out.
