# Evidence-backed topology discovery

Do **not** treat LLM-inferred architecture as ground truth.  
Build a directed, typed graph with provenance. Prefer an existing service-map capability if bound; otherwise use the portable JSON contract in `docs/chaos/schemas/topology.schema.json`.

## Start from the CUJ

Trace ingress → gateways / DNS / LB → application services → queues/consumers → databases/caches → external APIs → downstream workflows.  
Also discover **reverse callers** and **shared failure domains**.

Include when evidence exists (else `UNKNOWN`):

- Control plane, identity, certificates, configuration, feature flags
- Autoscaling, quotas, limits, partitions/shards
- Connection/thread pools, retry/timeout policies, health checks
- Replication and recovery paths
- Environment boundaries and ownership

## Independent sources (capability-bound)

Where authorized: cloud inventory; IaC desired vs actual; orchestrator workload APIs; traces/metrics; code/config clients; service catalog; runbooks; alerts; incidents; architecture docs.

Rules:

- Do not read secrets or unnecessary payloads.
- An absent **sampled** trace is **not** proof of an absent dependency.
- Preserve contradictions; do not overwrite conflicting evidence.
- Classify each record: `observed` | `declared` | `inferred` | `conflicting` | `stale` | `unknown`.

## Node and edge minimums

**Node:** stable identity, type, environment/account/region, owner (or `MISSING`), observed state, evidence refs, confidence.  
**Edge:** source, target, relation, direction, observed|declared, timestamp, provenance, confidence.

Distinguish logical services from ephemeral instances. Model shared resources explicitly.

## Freshness

- Record graph `version` and `snapshot_time`.
- Refresh material evidence each engagement using authorized read-only interfaces when available.
- Revalidate target identity and topology drift before any external experiment approval; material drift invalidates approval.
- Continuous collectors are **out of scope** for this skill. Kubernetes list/watch recovery (relist after HTTP 410) is a future-platform note only.

## Coverage report (required)

Produce `coverage.md` (see template) listing:

- CUJ paths covered
- Sources checked / unavailable / unauthorized
- Shared dependencies
- Excluded boundaries
- Unresolved dependencies and evidence gaps

If a critical path is `UNKNOWN`, **do not** claim a complete blast radius.
