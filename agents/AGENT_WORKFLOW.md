# Agent Workflow

Agents should follow this workflow for implementation tasks.

## 1. Understand

- Read the issue.
- Read the project profile.
- Inspect relevant files.
- Identify commands for Docker Compose, install, dev, test, lint, build, and type check.

## 2. Plan

- Restate the smallest useful implementation.
- Identify files likely to change.
- Avoid touching unrelated areas.

## 3. Implement

- Follow existing patterns.
- Keep changes scoped.
- Keep business logic in the right layer.
- Avoid unnecessary abstractions.

## 4. Verify

- Run the verification method from the issue.
- Run relevant project checks.
- Run Docker Compose checks when services changed.
- Do visual or manual checks for UI/API workflows when needed.

## 5. Report

Final response should include:

- What changed
- Acceptance criteria status
- Files touched
- Verification done
- Known gaps
