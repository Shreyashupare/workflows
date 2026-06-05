# Project Bootstrap

Use this checklist when applying this workflow repo to a new project.

## 1. Define Project Basics

Use [templates/canvas/project-canvas.html](templates/canvas/project-canvas.html) if a visual planning board helps.

- Project name
- Project key
- Stack
- Package manager
- Main modules
- Required services
- Test, lint, build, and type-check commands

## 2. Copy Required Templates

Copy or adapt:

```text
templates/AGENTS.md
templates/project-profile.md
templates/issue-template.md
templates/github/pull_request_template.md
```

## 3. Add Docker Compose

Prefer Docker Compose for local services.

Required for projects with service dependencies:

```text
docker-compose.yml
.env.example
```

Document commands in the project profile.

## 4. Add GitHub Setup

Add as needed:

```text
templates/github/js-ts-ci.yml
templates/github/dependabot.yml
templates/github/codeql.yml
```

## 5. Add Docs Folder When Needed

Use:

```text
docs/
  adr/
  api/
  specs/
```

Only create docs that the project will maintain.

## 6. Confirm Before Coding

Before implementation starts:

- Project profile exists
- Project key is chosen
- Docker Compose setup is defined where needed
- Issue follows the required format
- Verification method is known
- Agent rules are available
- [checklists/PROJECT_INITIALIZATION_CHECKLIST.md](checklists/PROJECT_INITIALIZATION_CHECKLIST.md) is complete
