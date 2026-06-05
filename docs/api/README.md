# API Docs

Use this folder for API contracts and examples.

## Preferred Format

Use OpenAPI for HTTP APIs when the API has external consumers, frontend consumers, or multiple services.

Recommended file:

```text
docs/api/openapi.yaml
```

## What To Document

- Endpoints
- Request body
- Response body
- Auth requirements
- Error responses
- Pagination rules
- Rate limits, if any
- Webhooks, if any

## Rule

If an API is changed, the API spec or API notes must be updated in the same task.
