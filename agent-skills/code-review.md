# Code Review Skill

Use this prompt when asking an AI agent to review code.

## Prompt

Review this change as a senior engineer.

Prioritize:

1. Bugs and behavioral regressions
2. Security issues
3. Broken acceptance criteria
4. Missing tests
5. Risky architecture or unnecessary complexity
6. Naming, readability, and maintainability

Rules:

- Findings first.
- Include file and line references when available.
- Explain why each issue matters.
- Do not focus on style unless it affects correctness or maintainability.
- Do not rewrite the implementation unless asked.
- If no issues are found, say that and mention remaining risk or test gaps.

Output format:

```text
Findings
- [severity] file:line - issue and impact

Open Questions
- question, if any

Summary
- short summary of reviewed change
```
