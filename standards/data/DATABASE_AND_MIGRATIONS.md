# Database And Migrations

Use these rules for database-backed projects.

## Schema Changes

- Use migrations for schema changes.
- Keep migrations focused.
- Do not edit old migrations after they have been shared or deployed.
- Include rollback strategy when the migration is risky.
- Document data-impacting changes in the PR.

## Data Model Rules

- Use clear names for tables, collections, fields, and relations.
- Define ownership and permission behavior for user-owned data.
- Add indexes for frequent lookups and joins.
- Avoid over-normalizing before the domain is clear.
- Avoid storing derived data unless there is a reason.

## Common Fields

Use project convention for:

```text
id
created_at
updated_at
deleted_at
```

If using camelCase database fields, document that in the project profile.

## Transactions

Use transactions when multiple writes must succeed or fail together.

Examples:

- Create order and payment record
- Update account balance and transaction history
- Create user and default workspace

## Seed Data

- Keep seed data minimal.
- Do not use production secrets in seeds.
- Separate local/dev seed data from test fixtures.

## Verification

For DB changes, verify:

- Migration runs
- App starts after migration
- Important queries still work
- Rollback or mitigation is understood for risky changes
