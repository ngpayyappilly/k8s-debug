# Learning path — Practitioner SRE

**Goal:** Ship reliability improvements with Google-grade mechanics.

## Core loop (continuous)

1. `sli-slo-design` → `alerting-on-slos` → `alert-noise-reduction`
2. `incident-management` → `learning-from-incidents` → `error-budget-policy`
3. `eliminating-toil` → `automation-tooling` → `software-engineering-in-sre`

## Depth tracks (pick based on role)

### Traffic & failure

`load-management` → `handling-overload` → `cascading-failures` → `designing-for-resilience` → `chaos-engineering`

### Data & pipelines

`data-pipelines` → `data-integrity` → `disaster-planning`

### Delivery

`release-engineering` → `canarying-releases` → `testing-for-reliability` → `chaos-engineering` → `reliable-launches`

### Design

`nalsd-system-design` → `simplicity` → `capacity-planning` → `seasonal-peak-readiness` → `composing-slos`

### Modern / AI

`cloud-reliability` → `sre-supports-ai` → `ai-supports-sre` → `anomaly-detection`  
(Always keep humans in the loop for irreversible actions.)

### Safety science (advanced)

`safety-engineering-stpa-cast` after solid postmortem practice → feed constraints into `chaos-engineering`

## Quarterly practice

- One noise-reduction campaign (`alert-noise-reduction`)
- One error-budget policy negotiation
- One DR/restore drill (`data-integrity` / `disaster-planning`)
- One chaos/game-day on a proven failure class (`chaos-engineering`)
- Ahead of peak season: dependency scorecard + GO/NO-GO (`seasonal-peak-readiness`)
- One platform/paved-path improvement (`platform-engineering-sre`)
