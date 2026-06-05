# Testing Strategy

Testing should prove important behavior without making the code hard to change.

## What Must Be Tested

- Business rules
- Auth and permissions
- Validation
- API contracts
- Important UI workflows
- Bug fixes that can regress
- Data migrations or critical data behavior

## Test Types

## Unit Tests

Use for focused business logic, utilities, and services.

Good targets:

- Service methods
- Pure helpers
- Validation logic
- Permission rules

## Integration Tests

Use when behavior depends on multiple parts working together.

Good targets:

- API endpoint with service and database
- Repository with database
- Auth-protected route

## E2E Tests

Use for critical flows only.

Good targets:

- Signup/login
- Payment
- Important create/update workflows
- Mobile or web flows that users rely on

## Frontend Checks

For UI changes, verify:

- Desktop layout
- Mobile layout
- Loading state
- Empty state
- Error state
- Important interactions

## Bug Fix Rule

When fixing a bug, add a regression test when practical.

If a regression test is not practical, document the manual verification method.

## Avoid

- Testing implementation details
- Mocking everything by default
- Snapshot-only tests for meaningful behavior
- Large brittle tests for small logic
