# Feature Specs

Use this folder for completed feature specs.

A feature spec should be created when a feature is large enough that future developers or agents need one place to understand what was built.

## Recommended Format

```text
docs/specs/<ticket-id>-<short-title>/
  spec.md
  decision.log
  timeline.log
```

Example:

```text
docs/specs/TA-104-create-alarm/
  spec.md
  decision.log
  timeline.log
```

## Feature Spec Format

```md
# <Ticket ID>: <Feature Title>

## Context

What was built and why?

## Final Behavior

What does the completed feature do?

## Acceptance Criteria

What observable outcomes are supported?

## Implementation Summary

Which modules, files, APIs, screens, or data models changed?

## API Contract

Endpoints, request examples, response examples, or link to OpenAPI.

## Verification

Tests, lint, build, screenshots, manual checks, or API checks.

## Follow-Ups

Known gaps or future improvements.
```

Use [../../specs/SPEC_LOGS.md](../../specs/SPEC_LOGS.md) for `decision.log` and `timeline.log`.
