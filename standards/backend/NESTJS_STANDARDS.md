# NestJS Standards

Use these standards for NestJS projects unless the project profile says otherwise.

## Module Structure

Prefer feature modules:

```text
src/alarms/
  alarms.module.ts
  alarms.controller.ts
  alarms.service.ts
  dto/
  entities/
  constants/
  errors/
  alarms.service.spec.ts
```

## Controllers

- Keep controllers thin.
- Use controllers for routing, request parsing, and response shape.
- Do not put business logic in controllers.
- Use DTOs for input validation.

## Services

- Put business logic in services.
- Keep service methods focused.
- Avoid services that become mixed-purpose utility classes.
- Extract repository/client logic when service methods become hard to test.

## DTOs

- Use explicit DTOs for request bodies and query params.
- Validate required fields.
- Keep DTOs close to the module they belong to.

## Repositories

Use repositories or data access classes when database logic is repeated, complex, or should be isolated for tests.

Do not add repository layers only for ceremony.

## Errors

- Prefer NestJS HTTP exceptions at API boundaries.
- Keep domain/application errors separate when useful.
- Do not leak internal database or integration errors to clients.

## Tests

- Unit test business logic in services.
- Add controller or e2e tests for important request behavior.
- Add regression tests for bug fixes.
