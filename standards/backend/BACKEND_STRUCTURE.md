# Backend Structure

Backend code should keep framework glue, business logic, validation, data access, and shared utilities separate.

## Recommended Layers

- Routes/controllers: handle request and response only.
- DTOs/schemas: validate and shape input.
- Services/use cases: contain business logic.
- Repositories/data access: talk to the database or persistence layer.
- Entities/models: represent domain or database objects.
- Constants: stable values used across a module.
- Errors: named application errors or error helpers.
- Utils/helpers: small reusable pure helpers.

## Rules

- Keep controllers thin.
- Do not put business logic in routes.
- Validate input before business logic runs.
- Keep database queries out of controllers.
- Keep external API calls behind services or clients.
- Keep module-specific constants inside the module.
- Put shared constants only where they are truly reused.
- Avoid large generic `utils` folders.

## Suggested Module Shape

```text
src/<module>/
  <module>.controller.ts
  <module>.service.ts
  <module>.repository.ts
  dto/
  entities/
  constants/
  errors/
  tests/
```

Use the framework's existing structure when it differs.

## Constants

Use constants for values that are stable and reused.

Good:

```text
DEFAULT_PAGE_SIZE
MAX_TITLE_LENGTH
ALARM_STATUS
```

Avoid constants for values that are used once and clearer inline.

## Errors

Use named errors when the error is part of application behavior.

Examples:

```text
ProjectNotFoundError
AlarmAlreadyExistsError
PermissionDeniedError
```

Error messages should be clear but should not expose secrets or internal system details.

## Utils And Helpers

Use helpers for small reusable logic.

Good helpers:

- Date formatting
- Slug generation
- Pagination calculation
- Object mapping

Avoid helpers that hide business decisions. Business rules belong in services or domain logic.
