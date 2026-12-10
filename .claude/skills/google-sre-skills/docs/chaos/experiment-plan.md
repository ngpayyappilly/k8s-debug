# Experiment plan design (planning only)

This skill produces machine-readable + human-readable **plans**.  
It does **not** inject faults. External policy/executors enforce scope.

## Failure-mode selection

Keep basics-before-cleverness. Select modes from stack evidence, incident history, vendor docs, resource constraints, and graph relationships. Explore hard and gray failures:

- Slow/partial dependency, saturation, retry amplification
- Load skew / hot partitions, queue backlog, rebalance / scaling ceilings
- Resource exhaustion, stale data/config, partial rollout
- DNS / identity / certificate failure, failover, control-loop hazards

Map correlated/shared domains **before** multi-fault scenarios.  
Never assert a generic catalog entry applies without evidence — mark `HYPOTHESIZED` and ask for confirmation.

## Falsifiable hypothesis

Under specified workload and fault, named customer SLI remains within bound during window W1 and recovers within window W2.

Include: affected vs unaffected populations, propagation chain, predicted bottleneck, expected alert, available evidence, likely detection gap, mitigations, verification plan.

If SLO/SLI missing → `sli-slo-design` or `NEEDS_EVIDENCE` — no pass/fail.

## Predicted vs enforced scope

- **Predicted blast radius:** includes indirect/correlated impact and uncertainties.
- **Enforced action scope:** exact target IDs only (no wildcards). Belongs to external policy.

If a dependency can reach another account/tenant/shared pool → investigate with evidence or **block escalation**.

## Control and safety checklist (fail closed)

Mandatory for any non-dry plan path:

- [ ] Owner + approver identified
- [ ] Environment/target identity exact and current
- [ ] Graph freshness within agreed limit (or `BLOCKED`)
- [ ] No conflicting active incident/change (or accepted with documented exception)
- [ ] Error-budget / risk headroom stated (or `MISSING` → block live)
- [ ] Baseline stability + telemetry availability/freshness
- [ ] Alert routing verified for CUJ signals
- [ ] Independently enforced stop mechanism (not LLM judgment)
- [ ] Recovery/cleanup plan; backup/restore when relevant
- [ ] Cost caps; on-call readiness
- [ ] External executor policy + separately scoped identity described (skill cannot certify)

Abort gates (examples — use **actual** SLOs/risk limits, not universal numbers):

- Customer-facing error rate / latency
- SLO burn rate
- Saturation / unexpected spillover
- Fault duration or target-count caps
- Telemetry loss or staleness
- Incident declaration / operator kill switch

Each gate: metric/query, threshold, window, source, freshness, owner, action.  
No automatic resume after abort. Stopping injection ≠ reversing damage — verify CUJ recovery.

## Isolation checklist (ISOLATED_VALIDATION)

- [ ] Network isolation from production
- [ ] No production credentials or endpoints
- [ ] Synthetic/sanitized data
- [ ] Cost/time limits + teardown
- [ ] Commands/templates labeled **do not run by default**

## Evidence levels (findings)

`UNKNOWN` · `HYPOTHESIZED` · `OBSERVED_CONFIG` · `MODELED` · `REPRODUCED_ISOLATED` · `VALIDATED_NONPROD` · `VALIDATED_PROD`

Dry findings must not be labeled production-validated.  
Outcomes: `NOT_ASSESSED` · `PREDICTED_RISK` · `INCONCLUSIVE` · `BLOCKED` · `REPRODUCED_FAILURE` · `VALIDATED_WITHIN_SCOPE`

Schema: `docs/chaos/schemas/experiment-plan.schema.json`  
Template: `docs/chaos/templates/experiment-plan.yaml`
