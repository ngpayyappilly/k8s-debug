---
name: sli-slo-design
description: >-
  Design customer-centric SLIs and SLOs from critical user journeys using Google SRE guidance: elicit CUJs, define good/total/null events, pick measurement points, set foundational targets, and draft SLO docs. Use when creating or revising SLIs/SLOs, writing SLO docs, or choosing what to measure.
---

# SLI / SLO Design

**Domain:** `foundations`  
**Sources:** SRE Book 1e Ch4, Workbook Ch2–3 + App A, SRE Book 2e Ch8

## When to use

- New service needs SLIs/SLOs
- Existing SLOs are ignored or always green/red
- Writing an SLO document
- Agent must elicit critical user journeys before proposing SLIs
- Per-customer or client-side reliability questions

## Principles

- Never invent CUJs or SLIs from service names alone — elicit journeys from owners first.
- Prefer SLI = good_events / valid_events (0–100% scale → natural error budget).
- Every event is good, bad, or null (excluded). Wrong denominator = wrong signal.
- Measure from the user's perspective (edge / client / CUJ), then scope to the work unit that does the real job.
- Separate objectives: availability, latency, freshness, correctness, completeness.
- 100% is wrong; start from data; foundational targets near current compliance before aspirational.
- Document clarifications and caveats (exclusions, measurement point, known blind spots).

## Workflow

1. STOP and run the Critical User Journey interview (extras) if CUJs are missing or vague — do not draft SLIs yet.
2. For each CUJ: name the user, steps, success look, and user-visible failure modes.
3. Map each failure mode to an SLI type and a measurement point (client, edge, work-span, prober, pipeline watermark).
4. Write the SLI as a ratio with explicit good / valid / null definitions and the exact work unit scoped in.
5. Validate columns/labels exist; sample true/false/null events against real traffic or traces.
6. Analyze ≥28–30 days of history (scrub known anomalies / freezes); compute historical compliance.
7. Set foundational target near compliance with small headroom (~0.5–2%); note aspirational as a follow-on.
8. Derive error budget = 100% − SLO; choose window (commonly 28–30 days).
9. Write SLO document (docs/templates/slo-document.md) and list open questions for owners.
10. Wire burn-rate alerts (skill: alerting-on-slos) and error-budget policy before celebrating.

## Decision guide

- HTTP APIs: success = app-defined good response (often non-5xx); latency with dual thresholds (e.g. 90%/99%).
- Pipelines: freshness + completeness + correctness probers beat raw job success.
- Low volume: longer windows and/or min-request guards; expect spiky burns.
- If owner cannot name a CUJ → treat as discovery task; propose candidate journeys and ask them to confirm/rank.
- If only infra metrics exist → instrument or probe the CUJ before claiming an SLO.
- Per-customer SLOs (2e): only when contracts/segmentation justify complexity.

## Output template

```markdown
# SLO draft
- Service:
- CUJs (confirmed by):
- Per CUJ:
  - User-visible success / failure:
  - SLI type + measurement point:
  - Good / valid / null definitions:
  - Work-unit scope:
  - Historical compliance (window):
  - Foundational SLO + headroom:
  - Error budget:
- Exclusions / caveats:
- Open questions for owners:
- Alerting + policy plan:
```

## Anti-patterns

- Drafting SLIs without interviewing for CUJs.
- CPU/disk/queue depth as proxies for user happiness.
- Aspirational targets far above current reality with no plan.
- Undefined denominators, heartbeats, or healthchecks polluting success rate.
- Root-receive / whole-trace SLIs when a specific work span does the job.
- One global SLO that hides critical journeys behind high-volume noise.

## Agent rule: elicit before invent

If the user has not confirmed critical user journeys, **ask these questions first**
(adapt wording; do not skip). Capture answers before writing formulas.

### Critical User Journey interview

1. **Who is the user?** (end customer, internal operator, partner API, batch consumer)
2. **What is the job to be done?** One sentence: "When X, the user needs Y so that Z."
3. **What are the steps in the happy path?** List 3–7 steps the user or client takes.
4. **Which steps are critical vs optional?** Rank; only critical steps need SLOs first.
5. **What does success look like to the user?** (page renders, send accepted, export ready, data fresh enough)
6. **What failures hurt most?** Timeout, hard error, wrong data, stale data, partial completion, silent drop.
7. **Where should we measure?** Client RUM, edge/LB, application work span, synthetic prober, pipeline watermark.
8. **What traffic is out of scope?** Healthchecks, internal admin, canaries, retries, known test tenants.
9. **What is peak vs typical?** Seasonality, launches, batch windows — may need separate windows or guards.
10. **Who owns the journey and the page?** Product + eng + on-call; no owner → no SLO yet.

Prefer 1–3 CUJs per service for v1. More journeys only after the first set is measured and alerted.

## SLI event semantics

| Return | Meaning |
|--------|---------|
| good | Event met the user promise (counts toward compliance) |
| bad | Event failed the promise (consumes error budget) |
| null | Excluded from the denominator (out of scope) |

Write the ratio as `good / (good + bad)`. Never leave null rules implicit.

## Canonical SLI shapes

| Type | Example good event |
|------|--------------------|
| Availability | Request returns app success (not merely TCP OK) |
| Latency | Completes under threshold T (often dual: e.g. 90% and 99%) |
| Freshness | Read uses data younger than T |
| Correctness | Prober expected == actual |
| Completeness | Batch processed all eligible records |

## Work-unit scoping

Anchor the SLI to the unit of work that delivers the CUJ step — not ambient traffic:

- Prefer the operation span / handler / consumer that does the job.
- Avoid raw root receive alone unless the service is that simple.
- Avoid child infra spans (DB/cache/queue) as the sole SLI unless that *is* the CUJ.
- Exclude heartbeats and probes via null rules.

## Foundational vs aspirational

| Pattern | Example | Result |
|---------|---------|--------|
| Too much headroom | Compliance 99.9%, target 99.0% | Budget never burns; SLO ignored |
| Foundational | Compliance 99.7%, target 99.5% | Meaningful budget; earlier signal |
| Aspirational | Target 99.99% with 99.5% reality | Permanent red; no trust |

Ship foundational first; track aspirational as a reliability project with a plan.

## Dual latency thresholds

Workbook pattern: e.g. 90% < 400ms AND 99% < 850ms — separate budgets and burns.


## Related skills

`error-budget-policy`, `alerting-on-slos`, `composing-slos`, `monitoring-observability`, `chaos-engineering`, `seasonal-peak-readiness`

## Canonical references

- [Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [SLO document example](https://sre.google/workbook/slo-document/)
- [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

## Agent notes

- Prefer authorized evidence (metrics, tickets, pages, exports) over generic advice; if material evidence is missing, ask and label MISSING/UNKNOWN — never invent.
- Cite which Google SRE source informed a recommendation when useful.
- Keep outputs tactical: decisions, owners, next actions, explicit gaps.

