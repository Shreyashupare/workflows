# Spec-Driven Implementation Skill

Use this prompt for complex implementation tasks.

## Prompt

Follow spec-driven development for this issue.

Required steps:

1. Read the issue context, acceptance criteria, implementation pointers, and verification method.
2. Create or update the feature spec when required.
3. Maintain `decision.log` for decisions made without human confirmation.
4. Maintain `timeline.log` for major implementation steps.
5. Implement the smallest complete version.
6. Verify using the defined method, including Docker Compose checks when services changed.
7. Consolidate the final spec with a short decision and timeline summary.

Decision log entries must include:

- Decision
- Reason
- Alternatives considered
- Why selected
- Human review needed

Timeline entries must include:

- Step
- Start time
- End time or duration
- Result

Final response:

- Acceptance criteria status
- Important decisions
- Verification done
- Known gaps
