# Project Start

Before starting a new project or major feature, define the basics clearly.

## Required Project Context

1. What problem is this project solving?
2. Who will use it?
3. What is the smallest useful version?
4. What stack is being used?
5. What are the main modules, entities, or screens?
6. What must be tested?
7. What commands run install, dev, test, lint, and build?
8. What is the project key for ticket IDs and branches?
9. What services run through Docker Compose?

## Required Project Profile

Each project should maintain a short project profile using [templates/project-profile.md](templates/project-profile.md).

The profile helps developers and AI agents understand:

- Stack
- Architecture
- Folder structure
- Commands
- Docker Compose setup
- Environment variables
- Testing strategy
- Project-specific rules
- Project key for branches, tickets, commits, and PRs

## Recommended Project Docs

Projects with meaningful APIs, architecture decisions, or completed feature specs should use:

```text
docs/
  adr/
  api/
  specs/
```

Follow [docs/README.md](docs/README.md).

Use spec-driven development for complex or risky features. Follow [specs/SPEC_DRIVEN_DEVELOPMENT.md](specs/SPEC_DRIVEN_DEVELOPMENT.md).

For significant features, maintain:

```text
docs/specs/<ticket-id>-<short-title>/
  spec.md
  decision.log
  timeline.log
```

Follow [specs/SPEC_LOGS.md](specs/SPEC_LOGS.md).

## JavaScript And TypeScript Default

Until another stack is explicitly chosen, assume current project work is mainly:

- JavaScript or TypeScript
- Node.js
- React.js
- React Native
- NestJS where backend structure is needed

Do not add language-specific rules for other languages until they are actively used.

## Docker Compose Default

For local development, prefer Docker Compose for service dependencies.

Use Docker Compose for:

- Database
- Cache
- Queue
- Mail testing service
- Local object storage
- Search or other infrastructure services

Document exact Docker Compose commands in the project profile.

Follow [standards/docker/DOCKER_COMPOSE.md](standards/docker/DOCKER_COMPOSE.md).
