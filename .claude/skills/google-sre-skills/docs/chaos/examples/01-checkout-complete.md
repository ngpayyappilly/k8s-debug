# Example 1 — Complete dry plan (fictional checkout)

**Decision state:** `PLAN_READY_FOR_EXTERNAL_REVIEW`  
**Mode:** `DRY_ANALYSIS` (plan also drafts a future `ISOLATED_VALIDATION`)  
**execution_authorized:** false

## CUJ

Shopper completes checkout: submit order → API → queue → worker → shared order database → confirmation.

## Steady state (supplied by owner)

- Availability SLI: successful checkout confirmations / valid checkout attempts ≥ 99.5% (28d)
- Latency SLI: p99 confirmation < 2s for valid attempts

## Topology (evidence-backed summary)

| Node | Evidence class |
|------|----------------|
| edge-lb | observed (inventory export) |
| checkout-api | observed |
| orders-queue | declared (IaC) + observed (metrics) |
| orders-worker | observed |
| orders-db (shared) | observed |

Shared dependency: `orders-db` also serves `returns-api` (declared in service catalog).

## Hypothesis

While checkout runs at weekday peak, checkout availability stays ≥ 99.5% over 15m even if `orders-queue` publish latency rises to 5s; recovers within 10m after fault stops. Abort if confirmation error rate > 2% for 3m.

## Basics first

Queue publish stall + worker retry amplification before multi-fault with DB primary failover.

## Explicit non-claims

Dry graph prediction ≠ production validation. Isolated sandbox not yet proven (`isolation.proof_status: missing` until operator confirms).
