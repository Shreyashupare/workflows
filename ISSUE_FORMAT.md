# Issue Format

Every implementation issue should follow this format.

## 1. Context

Explain what needs to be done and why it matters.

Good context answers:

- What problem exists?
- Who is affected?
- Why is this change needed now?

## 2. Acceptance Criteria

Define exact observable outcomes.

Use clear checks like:

- User can create a project with name and description.
- API returns `201` on success.
- Invalid payload returns `400`.
- Created project appears in the project list.

Avoid vague criteria like:

- Make it better.
- Improve UI.
- Fix bugs.

## 3. Implementation Pointers

Tell the developer or agent where to look in the codebase.

Examples:

- API route: `src/projects`
- DTOs: `src/projects/dto`
- Tests: `src/projects/*.spec.ts`
- UI screen: `src/screens/Projects`
- Existing pattern: follow `src/users`

## 4. Verification Method

Define how completion is proven.

Examples:

- Run `npm test`
- Run `npm run lint`
- Run `npm run build`
- Verify screen on mobile and desktop
- Confirm API response with a request
- Check database record creation

If verification cannot be automated, describe the manual check clearly.

## Ticket ID

Every issue should have a ticket ID when the project uses tickets.

Use:

```text
<PROJECT_KEY>-<NUMBER>
```

Example:

```text
TA-101
```

The same ticket ID should appear in the branch name, PR title, and commit scope when practical.

See [github/BRANCH_AND_TICKET_NAMING.md](github/BRANCH_AND_TICKET_NAMING.md).

## Completed Feature Spec

If the issue creates a significant feature, update or create a completed spec in:

```text
docs/specs/<ticket-id>-<short-title>/
  spec.md
  decision.log
  timeline.log
```

Follow [docs/specs/README.md](docs/specs/README.md).

For spec logs, follow [specs/SPEC_LOGS.md](specs/SPEC_LOGS.md).
