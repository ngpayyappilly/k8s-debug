---
name: safety-engineering-stpa-cast
description: >-
  Apply STAMP/STPA/CAST safety engineering for hazard analysis and richer postmortems: model control loops, unsafe control actions, process-model flaws, and feedback blind spots beyond linear root cause. Use for complex incident learning, proactive change safety, and preparing STAMP-ready evidence.
---

# Safety Engineering with STPA / CAST

**Domain:** `operations`  
**Sources:** SRE Book 2e Ch12

## When to use

- Complex incident with multiple control failures
- Proactive hazard analysis for a change or seasonal peak
- Traditional 5 Whys / component-failure RC feels insufficient
- Preparing a control-structure map before chaos or architecture review

## Principles

- Accidents arise from inadequate control in sociotechnical systems, not only broken components.
- STAMP is the model; STPA is forward-looking hazard analysis; CAST is backward-looking accident analysis.
- Controllers act on a process model — wrong/stale models cause unsafe control even when parts work.
- Every loop needs controller, actuator, controlled process, and feedback sensors.
- Complements — does not always replace — classic blameless postmortems and chaos experiments.

## Workflow

1. Gather STAMP prep inputs (extras): CUJs/losses, controllers, actuators, sensors, recent incidents, scale/automation paths.
2. Scope losses of interest in user terms (data loss, failed send, unusable UI, stalled pipeline).
3. Draw the control structure for one CUJ: who commands what, through which actuator, with which feedback.
4. List process-model assumptions (what the controller believes is true) and where feedback can lie (green health check, wrong 404, lagging metrics).
5. Enumerate unsafe control actions (UCAs) for each control action: not provided / provided incorrectly / wrong timing / stopped too soon or applied too long.
6. Build causal scenarios that combine UCA + context (migration, peak load, deploy, shared fate).
7. Translate into enforceable constraints: timeouts, isolation, feedback signals, abort criteria, runbook checks.
8. Feed constraints into design, chaos hypotheses (`chaos-engineering`), and postmortem actions; assign owners.

## Decision guide

- If team is new → pilot STPA on one CUJ before mandating org-wide.
- If 'root cause' is a single machine → still ask which control loop failed to contain blast radius.
- If sensors only answer 'process up' → add CUJ/SLO feedback before claiming control.
- If automation can act faster than humans → treat the automator as a controller with its own UCAs.

## Output template

```markdown
# STPA/CAST worksheet
- Scope / losses (user terms):
- Prep inputs available / missing:
- Control structure (controller → actuator → process ← sensor):
- Process-model assumptions:
- Feedback blind spots:
- Unsafe control actions (by type):
- Scenarios (context + UCA):
- New constraints / owners / verification (test, chaos, alert):
```

## Anti-patterns

- Using STPA jargon without actionable constraints and owners.
- Stopping at component failure when a control loop allowed the loss.
- Healthcheck-only feedback for a multi-step CUJ.
- Treating STPA as paperwork after the design is frozen.

## Prepare for STAMP (what to collect first)

Before drawing loops, assemble:

| Input | Why |
|-------|-----|
| Confirmed CUJs + losses | Bounds what "accident" means |
| Controllers | Humans, autoscalers, deploy systems, WAF/rate limiters, retry clients, feature flags |
| Actuators | Config knobs, replica counts, timeouts, ACLs, kill switches, queue depth limits |
| Sensors / feedback | Healthchecks, SLIs/SLOs, lag, error rates, business KPIs, tickets |
| Shared fate | Multi-tenant pools, shared DBs, single edge, global control planes |
| Recent incidents / near-misses | Seed UCAs and flawed models |
| Change paths | Deploy, config, scale-up, traffic shift — who can act how fast |

Ask owners: "Who can force this journey into a bad state, how do they know it worked, and what stops them if feedback is wrong?"

## Four STPA unsafe control action types

| Type | Prompt |
|------|--------|
| Not provided | Missing timeout, retry budget, shed, isolation, or rollback |
| Provided incorrectly / wrong scope | Block shared IP; scale wrong pool; treat "not found" as hard failure |
| Wrong timing / order | Sync retries (thundering herd); scale arrives after cliff; race on migrate |
| Stopped too soon / applied too long | Abort cancelled early; unbounded call pins workers past LB idle |

## Process-model failure patterns (common in SRE)

- Green health while critical dependency path is dead
- Migration / partial state read as "entity missing"
- Autoscaler using a lagging or wrong metric
- Rate limits keyed by shared identity (IP) instead of tenant
- Operator believes freeze is on while a path still deploys

## CAST vs STPA

- **STPA:** design-time / change-time — prevent losses.
- **CAST:** after an accident — reconstruct control structure and why constraints failed.
Use CAST to improve the next STPA, not to blame individuals.


## Related skills

`learning-from-incidents`, `designing-for-resilience`, `chaos-engineering`, `cascading-failures`, `sli-slo-design`

## Canonical references

- [SRE Book 2e overview](https://sre.google/books/)
- [2e blog](https://cloud.google.com/blog/products/devops-sre/sre-book-second-edition)

## Agent notes

- Prefer authorized evidence (metrics, tickets, pages, exports) over generic advice; if material evidence is missing, ask and label MISSING/UNKNOWN — never invent.
- Cite which Google SRE source informed a recommendation when useful.
- Keep outputs tactical: decisions, owners, next actions, explicit gaps.

