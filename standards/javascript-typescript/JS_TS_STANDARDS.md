# JavaScript And TypeScript Standards

Use these standards for Node.js, React, React Native, and NestJS projects.

## TypeScript

- Prefer TypeScript for new projects.
- Avoid `any` unless there is a clear reason.
- Prefer explicit types at module boundaries.
- Let local variables infer types when obvious.
- Keep shared types close to where they are used unless reused broadly.

## Imports

- Keep imports organized by project convention.
- Avoid deep imports that depend on private internals.
- Prefer stable aliases only when configured and consistently used.

## Functions

- Keep functions focused.
- Prefer named functions for important behavior.
- Avoid long parameter lists; use an object when it improves clarity.
- Do not hide side effects in functions that look like pure helpers.

## Async Code

- Always handle promises intentionally.
- Avoid unhandled promise rejections.
- Use `async/await` when it improves readability.
- Keep retries, timeouts, and cancellation explicit for external calls.

## Validation

- Validate API input at boundaries.
- Validate environment variables during app startup where practical.
- Do not trust client-provided data.

## React

- Keep rendering logic readable.
- Avoid unnecessary state.
- Prefer derived values over duplicate state.
- Keep data fetching patterns consistent with the project.

## Node.js

- Keep environment config centralized.
- Do not read env vars throughout the codebase when a config layer exists.
- Avoid blocking work in request handlers.
