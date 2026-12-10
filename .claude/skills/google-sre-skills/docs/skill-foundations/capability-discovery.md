# Capability discovery and binding

**Version:** 1.0.0  
Skills must depend on **semantic capabilities**, not hard-coded vendor product aliases, internal dataset names, or MCP server nicknames.

Vendor names may appear only in:

- Historical attribution / literature citations
- Explicitly labeled optional adapters under `docs/skill-foundations/adapters/`
- User-selected provider context after binding

## Logical capability catalog

| Capability | Purpose | Access class |
|------------|---------|--------------|
| `discover_sources` | List authorized telemetry/inventory/doc sources | read |
| `describe_schema` | Fields/types/units for a dataset or metric | read |
| `query_metrics` | Time-series aggregates | read |
| `search_logs` | Log search (structured or unstructured) | read |
| `query_spans` | Span search / aggregates | read |
| `get_trace` | Fetch one trace by id | read |
| `query_events` | Discrete operational events | read |
| `query_profiles` | Continuous profiles | read |
| `get_topology` | Service/dependency graph snapshot | read |
| `get_inventory` | Cloud/orchestrator resource inventory | read |
| `get_config` | Non-secret desired/observed config | read |
| `get_deployments` | Deploy/change history | read |
| `get_incidents` | Incident/postmortem records | read |
| `get_slos` | SLO definitions and budget state | read |
| `get_docs` | Architecture/runbook pages | read |

Each binding records: provider, tool name, version (if known), supported operations, scope/tenant, field mapping, query dialect, retention, sampling, pagination, aggregation limits, authorization constraints.

## Resolution protocol

1. Discover tools exposed by the host (MCP `tools/list`, native integrations, or supplied files).
2. Inspect schemas/docs; bind logical capabilities to **authorized** operations.
3. Never assume a tool name or “readOnly” annotation proves permissions ([MCP annotation limitations](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)).
4. Emit per capability: `AVAILABLE` | `PARTIAL` | `UNAVAILABLE` | `UNAUTHORIZED` | `UNKNOWN`.
5. If ambiguous tenant/meaning → **ask the user**. Prefer a second source or offline export over guessing.
6. No hallucinated calls, fabricated results, auto-install, credential discovery, escalation, or mutation from skills.

## Skill behavior when unbound

- Continue with operator-supplied artifacts when possible.
- Label conclusions with evidence gaps.
- Do not invent provider-specific query dialects.
