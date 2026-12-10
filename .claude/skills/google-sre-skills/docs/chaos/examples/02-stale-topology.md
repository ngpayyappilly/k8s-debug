# Example 2 — Stale topology (fictional)

**Decision state:** `NEEDS_EVIDENCE`  
**Mode:** `DRY_ANALYSIS`

## What happened

Operator supplied last quarter's architecture diagram showing `checkout-api → orders-db` direct writes.  
Live inventory export shows writers go through `orders-worker` only; direct edge is **stale**.

## Correct agent behavior

1. Preserve **both** records: diagram edge `declared/stale`, inventory path `observed`.
2. Do **not** overwrite or invent a single “truth” without reconciliation.
3. Ask: “Which path is authoritative for today’s engagement, and can we refresh the graph?”
4. Set `critical_path_complete: false` until reconciled.
5. Do not claim complete blast radius; block non-dry plan approval on this graph hash.
