---
name: capacity-planning
description: >-
  Plan capacity the modern Google SRE way: demand forecasting, uncertainty, failure domains, shared-dependency cliffs, efficiency, and AI-era accelerator constraints. Use for capacity reviews, launches, seasonal peaks, and resource risk.
---

# Capacity Planning

**Domain:** `resilience`  
**Sources:** SRE Book 2e Ch15, SRE Book 1e (related load chapters)

## When to use

- Quarterly capacity plan
- Launch sizing
- Holiday / seasonal / campaign peak sizing
- GPU/TPU or scarce resource planning

## Principles

- Engineer to reduce fragile manual capacity planning where possible — but do not fly blind.
- Quantify uncertainty; plan for demand + failure domain loss.
- Headroom on the easy layer (CPU, brokers) is not headroom on shared deps (DB, connection pools, partitions).
- Simultaneous scale of many callers into one dependency is a correlated failure, not N independent plans.
- Efficiency and reclaiming stranded capacity are reliability work.
- AI fleets: fungibility, utilization/loss frameworks, power, and scheduling primitives matter.

## Workflow

1. Forecast demand with ranges; list drivers and leading indicators (incl. seasonality).
2. Map CUJs → critical path deps; score each dep's live headroom vs peak forecast.
3. Map capacity to failure domains; reserve for N+1 / region loss as required.
4. Identify bottlenecks and degrade plans when short; mark 'max replicas == partitions' as no horizontal headroom.
5. Set utilization targets and stranded capacity hunts.
6. For launches or peaks: peak model + soak + abort thresholds; prefer `seasonal-peak-readiness` for holiday windows.

## Decision guide

- If supply constrained → demand shaping + prioritization of CUJs.
- If callers scale before deps are green → NO-GO; fix deps first.
- If only average-day data → do not claim peak readiness.

## Output template

```markdown
# Capacity plan
- Demand forecast (range + seasonal drivers):
- CUJ → dependency scorecard:
- Failure domain assumptions:
- Headroom / cliffs:
- Efficiency actions:
- Launch/peak / abort plan:
```

## Anti-patterns

- Planning to average only.
- Ignoring correlated failures and shared deps.
- Raising every HPA min without a dependency scorecard.

## Related skills

`handling-overload`, `sre-supports-ai`, `reliable-launches`, `seasonal-peak-readiness`, `composing-slos`

## Canonical references

- [SRE Book 2e](https://sre.google/books/)
- [2e blog (capacity/AI themes)](https://cloud.google.com/blog/products/devops-sre/sre-book-second-edition)

## Agent notes

- Prefer authorized evidence (metrics, tickets, pages, exports) over generic advice; if material evidence is missing, ask and label MISSING/UNKNOWN — never invent.
- Cite which Google SRE source informed a recommendation when useful.
- Keep outputs tactical: decisions, owners, next actions, explicit gaps.

