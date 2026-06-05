# Workflows

Lightweight engineering standards, GitHub flows, issue formats, and agent rules for starting and maintaining projects.

This repo is intentionally small. A developer or AI agent should be able to scan the required docs quickly before starting work.

## Start Here

1. Read [MANDATORY_RULES.md](MANDATORY_RULES.md)
2. Follow [PROJECT_BOOTSTRAP.md](PROJECT_BOOTSTRAP.md) for new projects
3. Complete [Project initialization checklist](checklists/PROJECT_INITIALIZATION_CHECKLIST.md)
4. Use detailed standards only when relevant

## Core Docs

- [Project start](PROJECT_START.md)
- [Coding standards](CODING_STANDARDS.md)
- [Issue format](ISSUE_FORMAT.md)
- [GitHub flow](GITHUB_FLOW.md)
- [Agent rules](AGENTS.md)
- [Checklists](CHECKLISTS.md)

## Detailed Standards

- [Naming conventions](standards/shared/NAMING_CONVENTIONS.md)
- [JavaScript and TypeScript standards](standards/javascript-typescript/JS_TS_STANDARDS.md)
- [API design](standards/api/API_DESIGN.md)
- [Backend structure](standards/backend/BACKEND_STRUCTURE.md)
- [NestJS standards](standards/backend/NESTJS_STANDARDS.md)
- [Frontend structure](standards/frontend/FRONTEND_STRUCTURE.md)
- [Testing strategy](standards/testing/TESTING_STRATEGY.md)
- [Environment and config](standards/config/ENV_AND_CONFIG.md)
- [Database and migrations](standards/data/DATABASE_AND_MIGRATIONS.md)
- [Logging and monitoring](standards/observability/LOGGING_AND_MONITORING.md)
- [Docker Compose](standards/docker/DOCKER_COMPOSE.md)
- [Security and dependencies](standards/security/SECURITY_AND_DEPENDENCIES.md)
- [Spec-driven development](specs/SPEC_DRIVEN_DEVELOPMENT.md)
- [Spec logs](specs/SPEC_LOGS.md)
- [Project docs folder](docs/README.md)
- [Branch and ticket naming](github/BRANCH_AND_TICKET_NAMING.md)
- [GitHub Actions baseline](github/GITHUB_ACTIONS_BASELINE.md)
- [GitHub security workflows](github/SECURITY_WORKFLOWS.md)
- [Agent skills](agent-skills/README.md)
- [Project initialization checklist](checklists/PROJECT_INITIALIZATION_CHECKLIST.md)

## Templates

- [Issue template](templates/issue-template.md)
- [Project profile template](templates/project-profile.md)
- [Agent instructions template](templates/AGENTS.md)
- [Visual project canvas](templates/canvas/project-canvas.html)
- [JavaScript/TypeScript CI workflow](templates/github/js-ts-ci.yml)
- [Dependabot workflow](templates/github/dependabot.yml)
- [CodeQL workflow](templates/github/codeql.yml)
- [GitHub PR template](templates/github/pull_request_template.md)
- [ADR template](templates/docs/adr-template.md)
- [OpenAPI starter](templates/docs/openapi-starter.yaml)
- [Feature spec template](templates/specs/spec.md)
- [Decision log template](templates/specs/decision.log)
- [Timeline log template](templates/specs/timeline.log)

## Rule For Adding More Docs

Add a new file only when the rule is important, reused often, or too large to keep in an existing file.
