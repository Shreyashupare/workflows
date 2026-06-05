# Project Initialization Checklist

Use this checklist before starting implementation in a new project.

## Required Before Coding

- [ ] Project problem is defined.
- [ ] Primary users are defined.
- [ ] Smallest useful version is defined.
- [ ] Project key is selected.
- [ ] Branch, PR title, and commit ticket format are known.
- [ ] Stack is selected.
- [ ] Package manager is selected.
- [ ] Project profile is created.
- [ ] Agent instructions are copied or created.

## Docker Compose

- [ ] `docker-compose.yml` exists when service dependencies are required.
- [ ] `.env.example` exists when environment variables are required.
- [ ] Database service is defined if needed.
- [ ] Cache service is defined if needed.
- [ ] Queue service is defined if needed.
- [ ] Mail testing service is defined if needed.
- [ ] Object storage service is defined if needed.
- [ ] Ports are documented.
- [ ] Volumes are documented.
- [ ] `docker compose up -d` command is documented.
- [ ] `docker compose down` command is documented.

## Commands

- [ ] Install command is documented.
- [ ] Dev command is documented.
- [ ] Test command is documented.
- [ ] Lint command is documented.
- [ ] Build command is documented.
- [ ] Type-check command is documented if applicable.
- [ ] Security/dependency check command is documented.

## GitHub Setup

- [ ] PR template exists.
- [ ] Issue format is known.
- [ ] Branch naming format is known.
- [ ] Commit format is known.
- [ ] Baseline CI is added or planned.
- [ ] Dependabot is added or planned.
- [ ] CodeQL is added if project risk justifies it.

## Docs

- [ ] README exists.
- [ ] Project profile exists.
- [ ] `docs/adr` exists if architecture decisions are made.
- [ ] `docs/api` exists if API contracts are needed.
- [ ] `docs/specs` exists if significant feature specs are needed.
- [ ] OpenAPI file exists if API has frontend or external consumers.

## Security

- [ ] No secrets are committed.
- [ ] `.env` is ignored.
- [ ] Required env vars are listed in `.env.example`.
- [ ] Auth and permission rules are identified if applicable.
- [ ] Dependency vulnerability check is defined.

## Ready For First Issue

- [ ] Issue has context.
- [ ] Issue has observable acceptance criteria.
- [ ] Issue has implementation pointers.
- [ ] Issue has verification method.
- [ ] Required docs updates are known.
- [ ] Spec-driven development is selected if the feature is complex or risky.

## Final Readiness

- [ ] Developer can start project using documented commands.
- [ ] Agent can understand project rules without extra explanation.
- [ ] Docker Compose can start required services.
- [ ] First issue can be implemented and verified.
