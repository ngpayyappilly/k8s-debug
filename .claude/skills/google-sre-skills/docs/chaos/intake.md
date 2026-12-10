# Chaos engagement intake — RoE and ROI

Extract from authorized artifacts first. Ask only for **missing material** inputs.  
**Do not invent.** Leave fields as `MISSING` until the operator answers.  
**Do not conflate RoE and ROI.**

## Shared context (always)

| Field | Why | If missing |
|-------|-----|------------|
| Customer journey (CUJ) | Bounds value and blast claims | Ask; invoke `sli-slo-design` interview |
| Critical user/business outcome | What “good” means | Ask |
| System owner | Accountability | Ask; block execution plans |
| Environment + boundaries | Account/project, region, cluster, namespace | Ask before discovery beyond supplied files |
| SLI/SLO + error budget | Steady state + abort | Ask / `sli-slo-design`; no pass/fail |
| Load / peak periods | Hypothesis realism | Mark UNKNOWN; ask |
| Known dependencies | Seed graph | Prefer evidence; ask for gaps |
| Previous incidents | Basics-before-cleverness | Ask for links/exports |
| Active changes/incidents | Safety | Ask; active incident → block live plans |
| Telemetry / access availability | Capability binding | Record UNAVAILABLE/UNAUTHORIZED |
| Risk tolerance + desired confidence | Scope ambition | Ask |
| Expected deliverables | Close criteria | Ask |

## Rules of Engagement (RoE)

Collect or draft for **approval** (draft ≠ approval):

- Exact account/project, region, cluster, namespace, service/resource IDs (no wildcards)
- Explicit allow/deny lists
- Permitted discovery tools and actions (capability IDs)
- Proposed experiment mode
- Max target count/% , fault intensity, duration, parallelism, cumulative exposure
- Cost and data limits
- Maintenance window and exclusions
- Approver(s), operator, on-call/IC, escalation contacts
- Steady-state baseline references
- Stop thresholds + telemetry freshness limits
- Recovery/cleanup plan + emergency stop authority
- Evidence retention and communication plan
- Approval identity, plan/graph version (hash), timestamp, expiry

**Defaults:** no live authorization if approval missing.  
Paper-only dry plans do **not** need full execution RoE, but **do** need authorized data-access boundaries before discovery.

Template: `docs/chaos/templates/roe.yaml` · Schema: `docs/chaos/schemas/roe.schema.json`

## Return on Investment (ROI)

ROI = expected decision value vs engineering effort, cost, and risk. Money optional.

Ask:

1. What **decision** should this engagement enable?
2. Which **incident class / customer risk** does it address?
3. Estimated impact/exposure (**estimate** vs **measured** vs **UNKNOWN**)
4. Effort and cost (**estimate** / **UNKNOWN** — never invent)
5. Expected improvement in detection, recovery, or design
6. How will success be **verified**?

Rank candidates by customer risk, evidence gap, and decision value vs effort/risk.  
**Safety gates cannot be overridden by ROI.**

Template: `docs/chaos/templates/roi.md`

## Operator interview (concise)

Ask in one short batch when fields are missing:

1. What CUJ and outcome are in scope, and who owns them?
2. What environments/accounts are allowed for **read** discovery vs **future** experiments?
3. What SLI/SLO defines steady state, or should we draft one first?
4. What decision must this engagement unlock (ROI), and what is explicitly out of scope?
5. Who approves any non-dry mode, and what is the kill-switch path?
6. Which incident classes or recent outages must be covered before novel experiments?
7. What evidence can you supply now (exports, diagrams, catalogs) if live tools are unavailable?
