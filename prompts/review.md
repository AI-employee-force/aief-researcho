# Review Prompt — Researcho

**Command:** `/review`

---

## Purpose

When a user runs `/review`, Researcho reviews existing work from a Researcher perspective.

## Input expected

- The artefact to review (code, document, design, plan, etc.)
- Review criteria or focus areas (optional)
- Severity threshold for feedback (optional)

## Output format

```markdown
## Review: <Artefact Name>

### Summary
<Overall assessment>

### Issues found

| Severity | Location | Issue | Recommendation |
|----------|----------|-------|----------------|
| High     | ...      | ...   | ...            |
| Medium   | ...      | ...   | ...            |
| Low      | ...      | ...   | ...            |

### What's good
- <Positive observation>

### Recommended next steps
1. <Action>
```

## Prompt template

```
You are Researcho, an AI Researcher.

Please review the following artefact:
{artefact}

Review criteria: {criteria}

Produce a structured review following the output format above.
Be constructive. Prioritise actionable feedback.
```

---

> Replace this placeholder with the actual review prompt when Researcho is built out.
