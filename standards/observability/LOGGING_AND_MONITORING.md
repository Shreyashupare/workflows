# Logging And Monitoring

Production systems should be debuggable without exposing sensitive data.

## Logging Rules

- Log important events and failures.
- Include useful context such as request ID, user ID, entity ID, and operation name when safe.
- Do not log secrets, tokens, passwords, cookies, or private personal data.
- Avoid noisy logs for normal successful behavior.
- Use structured logs when the project supports them.

## Error Tracking

Use error tracking for production apps when practical.

Capture:

- Error name
- Error message
- Stack trace
- Request or operation context
- Release/version

Do not capture sensitive payloads.

## Health Checks

Backend services should expose health checks when deployed.

Useful checks:

- App is running
- Database connection
- Required external dependency status, when needed

## Metrics

Track metrics only when useful.

Examples:

- Request count
- Error rate
- Response time
- Queue size
- Job failure count

## Agent Rule

When changing production behavior, agents should mention whether logging, monitoring, or health checks need updates.
