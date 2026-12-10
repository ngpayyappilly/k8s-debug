---
name: testing-for-reliability
description: >-
  Build a reliability testing strategy: unit→integration→canary→fault injection→DR, plus emergent agentic testing themes from SRE Book 2e. Use when improving test strategy for production confidence.
---

# Testing For Reliability

**Domain:** `delivery`  
**Sources:** SRE Book 1e Ch17, SRE Book 2e Ch14

## When to use

- Strengthening release confidence
- Introducing chaos/fault injection
- Emergency rollout testing gaps

## Principles

- Tests reduce uncertainty; they do not create certainty.
- Production-like environments and progressive delivery catch what labs miss.
- Fault injection finds cascade and degrade bugs traditional tests miss.
- Basics from real incidents before clever novel experiments.
- Test the emergency path (rollback, flag off) regularly.

## Workflow

1. Map riskiest failure modes → missing tests (include postmortem classes).
2. Ensure critical CUJ integration coverage.
3. Add canary metrics as production tests.
4. For systemic resilience experiments, follow `chaos-engineering` (hypothesis, blast radius, abort).
5. Pilot fault injection in nonprod then limited prod blast radius.
6. Schedule DR / restore / failover tests.

## Decision guide

- If only unit tests gate prod → raise bar for critical services.
- If chaos is requested without SLO/steady-state → load `chaos-engineering` first.

## Output template

```markdown
# Reliability test plan
- Critical risks:
- Current coverage gaps:
- New tests / fault drills:
- Cadence:
```

## Anti-patterns

- Chaos without observability or abort.
- Never testing rollback.

## Related skills

`canarying-releases`, `disaster-planning`, `designing-for-resilience`, `chaos-engineering`

## Canonical references

- [Testing for Reliability](https://sre.google/sre-book/testing-for-reliability/)

## Agent notes

- Prefer authorized evidence (metrics, tickets, pages, exports) over generic advice; if material evidence is missing, ask and label MISSING/UNKNOWN — never invent.
- Cite which Google SRE source informed a recommendation when useful.
- Keep outputs tactical: decisions, owners, next actions, explicit gaps.

