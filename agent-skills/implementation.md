# Implementation Skill

Use this prompt when asking an AI agent to implement an issue.

## Prompt

Implement the issue using the project standards.

Before editing:

1. Read README, project profile, and relevant docs.
2. Inspect existing code patterns.
3. Identify package manager, test, lint, build, and type-check commands.
4. Identify Docker Compose commands when service dependencies exist.
5. Confirm context, acceptance criteria, implementation pointers, and verification method.

While editing:

- Make the smallest complete change.
- Follow existing naming and architecture.
- Keep business logic in the correct layer.
- Do not rewrite unrelated code.
- Preserve user changes.
- Add or update tests for important behavior.
- Update docs, API specs, ADRs, or completed feature specs when required.
- Use Docker Compose for service dependencies.

Final response:

- What changed
- Acceptance criteria status
- Files touched
- Verification done
- Known gaps
