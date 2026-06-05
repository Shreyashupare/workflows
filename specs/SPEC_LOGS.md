# Spec Logs

Use spec logs when following spec-driven development for significant features.

The goal is to preserve useful reasoning without creating a large process burden.

## Recommended Feature Spec Folder

For significant features, prefer a folder:

```text
docs/specs/<ticket-id>-<short-title>/
  spec.md
  decision.log
  timeline.log
```

Example:

```text
docs/specs/TA-101-create-alarm/
  spec.md
  decision.log
  timeline.log
```

## decision.log

Use `decision.log` for decisions made during implementation, especially decisions made by an AI agent without direct human confirmation.

Each entry should include:

- Time
- Decision
- Reason
- Alternatives considered
- Why this choice was selected
- Whether human review is needed

## timeline.log

Use `timeline.log` to track major implementation steps.

Each entry should include:

- Start time
- End time or duration
- Step name
- What happened
- Result

## Final Summary

When consolidating the feature spec, add a short paragraph summarizing:

- Important decisions
- Major implementation steps
- Time spent by phase when available
- Any decisions that need developer review
