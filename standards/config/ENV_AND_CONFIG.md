# Environment And Config

Configuration should be explicit, validated, and documented.

## Rules

- Keep required environment variables documented.
- Use `.env.example` for local setup.
- Never commit real secrets.
- Validate required config at startup when practical.
- Do not read environment variables throughout the codebase if a config layer exists.
- Keep frontend public environment variables clearly separated from private server variables.

## Naming

Use `SCREAMING_SNAKE_CASE`:

```text
DATABASE_URL
JWT_SECRET
API_BASE_URL
NODE_ENV
```

## Required Project Files

Projects should usually include:

```text
.env.example
docker-compose.yml
```

Use `.env` locally but do not commit it.

## Frontend Env

Frontend-exposed variables must use the framework-required public prefix.

Examples:

```text
NEXT_PUBLIC_API_URL
VITE_API_URL
EXPO_PUBLIC_API_URL
```

Do not put secrets in frontend-exposed variables.

## Config Validation

Validate:

- Required values exist
- Numbers are numbers
- URLs are valid
- Environment names are allowed
- Secrets are present in production
