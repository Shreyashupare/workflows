# Spec-Driven Development

Use spec-driven development for features that are complex, risky, or unclear.

Do not force this process for very small fixes.

## Flow

1. Write the issue using [ISSUE_FORMAT.md](../ISSUE_FORMAT.md).
2. Clarify acceptance criteria.
3. Add implementation pointers.
4. Define verification before coding.
5. Implement the smallest complete version.
6. Verify with tests, lint, build, and manual checks where needed.
7. Maintain `decision.log` and `timeline.log` when the feature is significant.
8. Create or update a completed feature spec in `docs/specs/` when the feature is significant.

## When A Spec Is Required

Create a spec when the task includes:

- New module
- New API contract
- New data model
- Auth or permission behavior
- Payment, notification, or integration logic
- Multi-screen workflow
- Major refactor
- Production behavior change

## Spec Rules For Agents

- Do not start coding if context and acceptance criteria are missing.
- Use implementation pointers to inspect the codebase first.
- Keep the implementation aligned with the spec.
- If the implementation must differ from the spec, explain why and update the spec.
- Final response must map completed work back to acceptance criteria.
- Maintain decision and timeline logs using [SPEC_LOGS.md](SPEC_LOGS.md).
