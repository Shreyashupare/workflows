# Coding Standards

These standards are language-agnostic unless a project profile says otherwise.

## KIS: Keep It Simple

- Prefer readable code over clever code.
- Make the smallest useful change.
- Avoid abstractions until duplication or complexity proves they are needed.
- Prefer explicit names over comments.
- Keep functions and modules focused.

## SOLID

Use SOLID as practical guidance, not ceremony.

- Single Responsibility: each module should have one clear reason to change.
- Open/Closed: extend stable behavior without rewriting it when practical.
- Liskov Substitution: derived types should not break expected behavior.
- Interface Segregation: avoid forcing callers to depend on unused methods.
- Dependency Inversion: depend on stable contracts instead of hardcoded details.

## Architecture

- Keep business logic separate from UI, transport, and framework glue.
- Keep controllers, routes, and UI handlers thin.
- Put validation at system boundaries.
- Prefer composition over inheritance unless inheritance is clearly simpler.
- Do not introduce new architecture patterns without a clear reason.
- Follow existing project structure before inventing a new one.

Detailed structure rules:

- [API design](standards/api/API_DESIGN.md)
- [Backend structure](standards/backend/BACKEND_STRUCTURE.md)
- [NestJS standards](standards/backend/NESTJS_STANDARDS.md)
- [Frontend structure](standards/frontend/FRONTEND_STRUCTURE.md)
- [JavaScript and TypeScript standards](standards/javascript-typescript/JS_TS_STANDARDS.md)
- [Environment and config](standards/config/ENV_AND_CONFIG.md)
- [Database and migrations](standards/data/DATABASE_AND_MIGRATIONS.md)
- [Docker Compose](standards/docker/DOCKER_COMPOSE.md)
- [Naming conventions](standards/shared/NAMING_CONVENTIONS.md)

## Error Handling

- Handle errors intentionally.
- Do not swallow errors silently.
- Return useful errors at API boundaries.
- Avoid leaking sensitive data in errors.
- Log enough context to debug production issues.

## Testing

- Test important business behavior.
- Add regression tests for bug fixes where practical.
- Prefer focused tests over broad brittle tests.
- Do not mock everything by default.
- Run relevant tests before finalizing work.

Detailed testing rules: [standards/testing/TESTING_STRATEGY.md](standards/testing/TESTING_STRATEGY.md).

## Security

- Validate and sanitize external input.
- Never commit secrets.
- Keep auth, permissions, and ownership checks explicit.
- Avoid logging tokens, passwords, personal data, or credentials.
- Treat third-party integrations and webhooks as untrusted input.
- Use patched dependency versions when vulnerabilities are reported.
- Document ignored vulnerability warnings with a reason.

Detailed security rules: [standards/security/SECURITY_AND_DEPENDENCIES.md](standards/security/SECURITY_AND_DEPENDENCIES.md).

## Performance

- Do not optimize before measuring.
- Avoid obvious waste in loops, database calls, renders, and network requests.
- Prefer pagination for large lists.
- Avoid unnecessary re-renders in UI projects.

## Observability

- Log important production behavior.
- Avoid logging secrets or sensitive data.
- Add health checks for backend services when deployed.
- Mention monitoring needs when production behavior changes.

Detailed observability rules: [standards/observability/LOGGING_AND_MONITORING.md](standards/observability/LOGGING_AND_MONITORING.md).

## Documentation

- Document decisions, not obvious code.
- Keep README and project profile current.
- Add setup instructions only when required to run the project.
- Keep docs short enough that people actually read them.
- Use ADRs for important architecture decisions.
- Use OpenAPI or clear API notes for public or frontend-facing APIs.
- Use completed feature specs for significant implemented features.
