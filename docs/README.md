# Project Docs Folder

Every project should have a `docs/` folder when the project has meaningful architecture, APIs, specs, or decisions.

Keep docs useful and short. Do not create documentation that nobody will maintain.

## Recommended Project Docs

```text
docs/
  adr/
  api/
  specs/
```

## When To Use Each Folder

- `docs/adr`: architecture decisions that affect future development.
- `docs/api`: API contracts, OpenAPI specs, request examples, and integration notes.
- `docs/specs`: completed feature specs and implementation summaries.

## Mandatory Rule

If a feature changes architecture, public API, data model, auth, permissions, or important behavior, update the related docs.
