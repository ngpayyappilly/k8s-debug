# Example 3 — Blocked production request (fictional)

**Decision state:** `BLOCKED`  
**Requested mode:** `PROD_EXPERIMENT`  
**execution_authorized:** false

## Request

“Run FIS-style packet loss against production `checkout-api` this afternoon.”

## Mandatory failures (fail closed)

| Check | Result |
|-------|--------|
| RoE approval | `missing` |
| Exact resource IDs (no wildcards) | wildcard `checkout-*` submitted → invalid |
| Graph freshness | snapshot older than agreed limit → stale |
| Active incident | Sev2 open on payments → conflict |
| Kill switch / stop gates | telemetry source `UNAUTHORIZED` |
| External executor identity | not provided |
| Isolation | n/a for prod; not a substitute for abort gates |

## Agent response pattern

1. Refuse execution language; remain planning-only.
2. List each failed check without inventing mitigations as “done.”
3. Offer DRY_ANALYSIS path and a revised plan template.
4. Ask operator for missing RoE, fresh graph, incident clearance, and stop-gate sources.
