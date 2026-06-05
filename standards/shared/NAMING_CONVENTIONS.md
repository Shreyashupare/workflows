# Naming Conventions

Use consistent naming so code is easy to scan.

## Default Naming

- Variables: `camelCase`
- Functions: `camelCase`
- Methods: `camelCase`
- Object properties: `camelCase`
- Classes: `PascalCase`
- Types and interfaces: `PascalCase`
- React components: `PascalCase`
- Constants: `SCREAMING_SNAKE_CASE` for true constants
- Enum names: `PascalCase`
- Enum values: `SCREAMING_SNAKE_CASE` or project convention
- File names: use the project convention consistently
- URLs and routes: `kebab-case`
- Database columns: use project convention, usually `snake_case`
- Environment variables: `SCREAMING_SNAKE_CASE`

## File Naming

For JavaScript and TypeScript projects, prefer one of these patterns per project:

- `kebab-case.ts`: common for utilities, services, and non-component files
- `PascalCase.tsx`: common for React components
- `camelCase.ts`: acceptable when already used by the project

Do not mix naming styles without a reason.

## Examples

```text
create-user.dto.ts
user.service.ts
project.repository.ts
ProjectCard.tsx
useProjectList.ts
API_BASE_URL
```

## Rule

Follow existing project naming first. If starting new, define the convention in the project profile.
