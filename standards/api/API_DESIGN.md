# API Design

Use these rules for HTTP APIs unless the project profile defines a different contract style.

## General Rules

- Keep API behavior predictable.
- Use nouns for resources.
- Use clear status codes.
- Validate all input at the boundary.
- Return consistent response and error shapes.
- Document public or frontend-facing APIs with OpenAPI or API notes.

## Routes

Prefer resource-based routes:

```text
GET /projects
POST /projects
GET /projects/:projectId
PATCH /projects/:projectId
DELETE /projects/:projectId
```

Use `kebab-case` for URL paths:

```text
/alarm-rules
/project-members
```

## Status Codes

- `200`: successful read or update
- `201`: successful create
- `204`: successful delete with no body
- `400`: invalid request
- `401`: unauthenticated
- `403`: authenticated but not allowed
- `404`: resource not found
- `409`: conflict
- `422`: valid request shape but invalid business input
- `500`: unexpected server error

## Response Shape

Use a consistent project-defined shape.

Example:

```json
{
  "data": {},
  "meta": {}
}
```

For errors:

```json
{
  "error": {
    "code": "PROJECT_NOT_FOUND",
    "message": "Project not found"
  }
}
```

## Pagination

Use pagination for list endpoints that can grow.

Common query params:

```text
page
limit
sort
order
```

Document pagination response metadata.

## OpenAPI

Use OpenAPI when:

- Frontend depends on the API
- External users consume the API
- Multiple services consume the API
- API behavior is important to preserve

Recommended file:

```text
docs/api/openapi.yaml
```
