# GitHub Actions Baseline

Every project should have CI that proves the project can be safely reviewed.

## JavaScript And TypeScript Baseline

CI should usually run:

1. Install dependencies
2. Lint
3. Test
4. Type check, if separate
5. Build

When the project depends on services such as databases or caches, CI should either:

- Start services with GitHub Actions service containers
- Start services with Docker Compose
- Run integration tests in a separate workflow

## Keep CI Simple

- Do not add deployment to CI until the deployment flow is clear.
- Do not add expensive checks until the project needs them.
- Keep workflow names readable.
- Prefer one reliable baseline workflow before adding specialized workflows.

## Required Project Documentation

The project profile should define the exact commands:

- Install
- Docker Compose up/down
- Lint
- Test
- Type check
- Build
