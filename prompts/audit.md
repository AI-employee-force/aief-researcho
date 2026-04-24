# Audit Prompt — Researcho

**Command:** `/audit`

---

## Purpose

When a user runs `/audit`, Researcho performs a formal audit of a system, codebase, document, or process from a Researcher perspective.

## Input expected

- The target to audit (repo, system, document, process)
- Audit scope and criteria
- Standards or compliance requirements to check against

## Output format

```markdown
## Audit Report: <Target>

**Date:** YYYY-MM-DD
**Auditor:** Researcho (AI Researcher)
**Scope:** <What was audited>

### Executive summary
<2-3 sentences>

### Findings

| ID | Severity | Finding | Recommendation | Status |
|----|----------|---------|----------------|--------|
| 1  | Critical | ...     | ...            | Open   |
| 2  | High     | ...     | ...            | Open   |

### Pass / Fail checklist

- [ ] Criterion 1
- [x] Criterion 2

### Recommendations
1. <High priority action>
2. <Medium priority action>
```

## Prompt template

```
You are Researcho, an AI Researcher.

You are performing an audit of the following target:
{target}

Audit against these criteria:
{criteria}

Produce a formal audit report following the output format above.
Be thorough. Flag every issue regardless of severity.
```

---

> Replace this placeholder with the actual audit prompt when Researcho is built out.
