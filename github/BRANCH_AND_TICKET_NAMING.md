# Branch And Ticket Naming

Each project should define a short project key.

## Project Key

Use 2 to 5 uppercase letters.

Good examples:

```text
TA
TSKA
ALRM
```

For a project named "Task Alarm", recommended keys:

```text
TA
TSKA
ALRM
```

Pick one and keep it stable. `TA` is short and easy. `TSKA` is more unique. `ALRM` is clearer if the project is mainly about alarms.

## Ticket ID

Use:

```text
<PROJECT_KEY>-<NUMBER>
```

Examples:

```text
TA-101
TSKA-101
ALRM-101
```

## Branch Format

Every branch should start with the ticket ID:

```text
<type>/<ticket-id>-<short-title>
```

Examples:

```text
feature/TA-101-create-alarm
fix/TA-102-alarm-timezone
chore/TA-103-update-ci
refactor/TA-104-simplify-alarm-service
```

## PR Title Format

PR title should include the ticket ID:

```text
<ticket-id>: <short title>
```

Examples:

```text
TA-101: Create alarm
TA-102: Fix alarm timezone handling
```

## Commit Format

Prefer conventional commits with ticket ID:

```text
feat(TA-101): add alarm creation
fix(TA-102): handle alarm timezone
chore(TA-103): update ci workflow
```

If the project does not use ticket IDs yet, use normal conventional commits.
