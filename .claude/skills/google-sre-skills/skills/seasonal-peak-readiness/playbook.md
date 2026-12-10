---
name: seasonal-peak-readiness
description: >-
  Prepare for holidays, seasonality, and campaign peaks: dependency scorecards, proven-vs-forecast volume, freeze/war-room discipline, staggered scale, and GO/NO-GO abort criteria. Use for Black Friday/Cyber Monday, year-end, or any correlated traffic surge readiness review.
---

# Seasonal Peak Readiness

**Domain:** `resilience`  
**Sources:** SRE Book 2e Ch15 (capacity), SRE Book 1e Ch21–22 (overload/cascades), SRE Book 2e Ch17 (resilience design), Building Secure & Reliable Systems (disaster prestaging themes)

## When to use

- Holiday / BFCM / year-end readiness
- Seasonal or campaign traffic spikes
- Simultaneous HPA/floor raises across many services
- War-room GO/NO-GO before a peak window

## Principles

- Last year's cleared volume is proof only if the same deps are healthy — not if every min replica was raised.
- Fragility + shared dependencies usually beat 'broker CPU looks fine'.
- Scale callers only after dependency cliffs are green; staggered beats simultaneous.
- Pre-scale without freeze + abort criteria increases Sev risk.
- Track sustain targets customers feel (lag, throttle≈0, CUJ SLOs), not only infra utilization.
- Unproven new paths in the peak window are first-class risks.

## Workflow

1. Define the peak window, CUJs, and success metrics (tie to `sli-slo-design` / SLOs).
2. Build a demand table: current baseline vs last proven peak vs stress (+X%).
3. Build a dependency scorecard: config/limit, live peak, headroom, simultaneous-scale risk (GO/NO-GO).
4. List collision math: which callers share the same primary datastore, cache, message-bus connections, RPC pools, or partition ceilings.
5. Sequence work: fix blockers → freeze risky change → stagger floor raises → soft-ramp unproven paths.
6. Prestaged ops: war room roster, dashboards, abort thresholds, comms, rollback owners (`disaster-planning`).
7. Optional: chaos/game-day the top cliffs in dry/isolated mode (`chaos-engineering`).
8. Publish GO / CONDITIONAL / NO-GO with explicit sustain targets and open gaps.

## Decision guide

- Dep blockers open + all mins raised together → NO-GO.
- Deps green + freeze on + staggered scale → GO for proven-peak class volume.
- Want +X% beyond proven → CONDITIONAL; abort on first cliff (lag, throttles, conn, disk).
- If enrich/consumer maxReplicas == partitions → do not treat 'more pods' as the recovery plan.

## Output template

```markdown
# Seasonal peak readiness
- Window / CUJs / success metrics:
- Demand: now vs proven peak vs stress:
- Dependency scorecard (GO/NO-GO):
- Collision / shared-fate notes:
- Sequence (deps → freeze → stagger):
- War room / abort thresholds:
- Decision: GO | CONDITIONAL | NO-GO
- Open gaps (do not pretend closed):
```

## Anti-patterns

- Raising every Confluence/HPA floor at once into known throttling deps.
- Treating last year as automatic proof without a live scorecard.
- No freeze / no abort / no war-room owner.
- Planning catch-up with horizontal scale that physically cannot exist.

## Dependency scorecard columns

| Layer | Config / limit | Live peak | Headroom | Simultaneous scale? |
|-------|----------------|-----------|----------|---------------------|
| (fill per critical dep) | | | | GO / NO-GO / BLOCKER |

## Sustain targets (examples — adapt to CUJs)

- Journey lag / freshness within agreed bound at peak
- Critical store throttles ≈ 0 sustained
- Shared DB CPU under agreed ceiling
- Broker disk / connection count under cliff with alarm lead time
- No deploys outside freeze except break-glass

## Agent interview (ask before drafting GO)

1. What is the peak window and which CUJs must hold?
2. What volume did we **prove** last peak vs what are we forecasting?
3. Which shared deps do many callers hit if floors rise together?
4. Where is horizontal scale impossible (partition / connection / quota ceilings)?
5. What is frozen, who runs the room, and what aborts a scale-up?


## Related skills

`capacity-planning`, `handling-overload`, `cascading-failures`, `disaster-planning`, `chaos-engineering`, `sli-slo-design`, `reliable-launches`

## Canonical references

- [SRE Book 2e](https://sre.google/books/)
- [Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Building Secure & Reliable Systems](https://google.github.io/building-secure-and-reliable-systems/)

## Agent notes

- Prefer authorized evidence (metrics, tickets, pages, exports) over generic advice; if material evidence is missing, ask and label MISSING/UNKNOWN — never invent.
- Cite which Google SRE source informed a recommendation when useful.
- Keep outputs tactical: decisions, owners, next actions, explicit gaps.

