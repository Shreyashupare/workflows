# Security And Dependencies

Security checks should be part of normal development, not only release time.

## Dependency Rules

- Use maintained packages.
- Prefer packages with clear ownership, recent releases, and active issue handling.
- Avoid adding packages for simple logic that can be implemented safely in a few lines.
- Pin or lock dependency versions with the project package manager lockfile.
- Upgrade vulnerable packages to patched versions.
- Do not ignore vulnerability warnings without documenting why.
- Avoid major version upgrades inside unrelated feature work.

## Vulnerability Checks

For JavaScript and TypeScript projects, run relevant checks:

```text
npm audit
npm outdated
```

Use the package manager equivalent when not using npm.

Examples:

```text
pnpm audit
yarn npm audit
```

## Exploit Risk Review

When a vulnerability is reported, check:

- Is the vulnerable package installed directly or transitively?
- Is the vulnerable code path used by this project?
- Is there a patched version?
- Does the fix require a major upgrade?
- Is there a safe temporary mitigation?
- Is the package exposed to untrusted input?

## Secrets

- Never commit secrets.
- Keep secrets in environment variables or secret managers.
- Rotate secrets if they are accidentally committed.
- Do not log tokens, passwords, API keys, cookies, or personal data.

## Security-Sensitive Areas

Apply extra review to:

- Authentication
- Authorization
- Payments
- File uploads
- Webhooks
- External API calls
- Database queries
- User-generated content
- Admin features

## Agent Rule

Agents must mention dependency or security risks when they touch packages, auth, permissions, external input, or deployment configuration.
