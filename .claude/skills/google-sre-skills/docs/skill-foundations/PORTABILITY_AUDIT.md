# Portability / telemetry audit (Phase 1)

**Date:** 2026-12-03  
**Checkout skill count:** 57 (validate after generate)  
**Scope:** Replace mandatory vendor tool coupling; fix telemetry language; keep methodology.

## Findings

| File | Original | Replacement / action | Rationale |
|------|----------|----------------------|-----------|
| `.cursor/skills/chaos-engineering/SKILL.md` | Workflow step “Execute…”; “HC” ambiguity | Planning-only DRY_ANALYSIS; “health check”; docs/chaos/* | Feedback: no invent; no fake execution authority |
| `.cursor/skills/seasonal-peak-readiness/SKILL.md` | Vendor datastore product names as required language | Shared datastore / message-bus / RPC pools | Semantic deps, not vendor lock |
| `.cursor/skills/safety-engineering-stpa-cast/SKILL.md` | “green HC” | “green health check” | Avoid vendor-tool alias confusion |
| Skills generally | No hard vendor-tool deps found in pack | Keep citations-only policy | §10.1 |
| New | — | `docs/skill-foundations/*` | Shared capability + telemetry + evidence |
| Repo policy | Generator/scripts in published tree | gitignore local `scripts/` / `*.py`; skills+docs only | Skill pack is not a code package |

## Intentional exceptions

- Literature URLs naming Google / AWS FIS / Principles of Chaos (engineering references, not runtime deps).
- Optional `docs/skill-foundations/adapters/` for future provider examples.
- Example text may say “FIS-style” as a fault class label in fictional blocked-prod story.

## Residual gaps

- Continuous topology collectors / K8s watch recovery: future-platform backlog only.
- Not every skill body was rewritten for full telemetry protocol; shared foundations are the binding contract for agents; representative tests cover chaos + envelope validation.
- Full mock dual-provider integration tests for incident/SLO/observability skills are starter fixtures only — expand as adapters land.
