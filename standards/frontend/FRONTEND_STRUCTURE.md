# Frontend Structure

Frontend code should keep views, components, hooks, services, constants, and types clear.

## Recommended Structure

```text
src/
  screens/
  components/
  hooks/
  services/
  state/
  constants/
  utils/
  types/
```

Use framework conventions when they already exist.

## Components

- Use `PascalCase` for component names.
- Keep components focused.
- Move reusable behavior into hooks.
- Move API calls out of components when logic grows.
- Avoid large components that mix layout, fetching, validation, and business rules.

## Hooks

- Use hooks for reusable React behavior.
- Name hooks with `use`.
- Keep hooks predictable and testable.

## Constants

- Keep screen-specific constants near the screen.
- Move constants to shared folders only when reused.

## Utils

Use utilities for pure reusable functions.

Avoid putting feature-specific business rules into generic utilities.

## React Native

- Keep platform-specific behavior explicit.
- Test important screens on relevant device sizes.
- Avoid hardcoded layout values that break small screens.
