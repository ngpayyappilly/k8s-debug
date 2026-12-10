# SLO document — {{service_name}}

**Owners:** {{team}}  
**Review cadence:** {{cadence}}  
**Window:** {{window_e.g._28_days}}  
**CUJs confirmed by:** {{name_date}}

## Critical user journeys (interview summary)

For each CUJ, capture answers from the `sli-slo-design` interview before writing formulas.

| CUJ | User | Job to be done | Critical steps | Success looks like | Worst failures | Measure where | Out of scope |
|-----|------|----------------|----------------|--------------------|----------------|---------------|--------------|
| 1 | | | | | | | |
| 2 | | | | | | | |

## Objectives

| Category | SLI (good / valid) | Null / exclusions | Measurement point / work unit | Historical compliance | Foundational SLO | Error budget |
|----------|--------------------|-------------------|-------------------------------|----------------------|------------------|--------------|
| Availability | | | | | | |
| Latency | | | | | | |
| Freshness / correctness / completeness | | | | | | |

### Event semantics

- **good:** 
- **bad:** 
- **null (excluded):** 

## Error budgets

For each objective: budget = 100% − SLO.  
Example: {{traffic}} valid events → {{allowed_bad}} bad events allowed.

## Clarifications & caveats

- What counts as success/failure:
- Known measurement blind spots:
- Seasonality / peak windows (link `seasonal-peak-readiness` if needed):

## Alerting

- Fast burn:
- Slow burn:
- Exhaustion / time-to-empty (if used):
- Runbooks:

## Error budget policy

Link: {{policy_url}} (see `error-budget-policy.md` template)

## Open questions for owners

- 

## Change history

| Date | Change | Author |
|------|--------|--------|
| | | |
