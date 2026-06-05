# Docker Compose

Projects should prefer Docker Compose for local development services instead of requiring every dependency to run directly on the host machine.

## Rule

Use Docker Compose for services such as:

- Database
- Cache
- Queue
- Mail testing service
- Local object storage
- Search engine

Application code may run on the host or inside Docker depending on the project, but service dependencies should be reproducible through `docker-compose.yml`.

## Required Files

Most backend or full-stack projects should include:

```text
docker-compose.yml
.env.example
```

Optional:

```text
Dockerfile
docker-compose.override.yml
```

## Compose Guidelines

- Use stable service names.
- Keep ports documented.
- Keep volumes named and explicit.
- Do not hardcode secrets.
- Prefer project-local service names in app config.
- Keep Compose minimal until the project needs more.

## Common Services

Example service names:

```text
api
web
db
redis
mail
storage
```

## Commands

Each project profile should define:

```text
docker compose up -d
docker compose down
docker compose logs
```

If app code also runs in Docker, define the exact dev command in the project profile.
