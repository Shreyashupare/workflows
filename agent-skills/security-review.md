# Security Review Skill

Use this prompt when asking an AI agent to review security risk.

## Prompt

Review this change for security and dependency risk.

Check:

1. Vulnerable or outdated packages
2. Missing patched versions
3. Unsafe input handling
4. Auth or permission bypass
5. Secret exposure
6. Unsafe logging
7. File upload or webhook risks
8. Injection risks
9. Dependency lockfile changes
10. CI or GitHub security checks
11. Dockerfile or Docker Compose risks

Rules:

- Findings first.
- Separate confirmed issues from possible risks.
- Recommend the smallest safe fix.
- Do not suggest major upgrades unless needed.
- Mention verification commands.

Output format:

```text
Findings
- [severity] issue and impact

Recommended Fixes
- fix

Verification
- command or manual check
```
