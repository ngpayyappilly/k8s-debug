# Portable evidence envelope

**Version:** 1.0.0  
Schema: `docs/chaos/schemas/evidence-envelope.schema.json` (shared by chaos and other skills).

## Purpose

Carry typed evidence without inventing metadata. Preserve native results where authorized. Keep sensitive payloads out of prompts by default (aggregates/metadata first; redact secrets/PII).

## Required fields

| Field | Meaning |
|-------|---------|
| `signal_kind` | logs \| structured_logs \| spans \| metrics \| events \| profiles \| topology \| config \| inventory \| other |
| `representation` | how it is stored/encoded |
| `provider` | bound provider id or `offline` |
| `source_ref` | dataset/tool/artifact reference |
| `schema_version` | if known, else `UNKNOWN` |
| `resource_scope` | account/env/service boundaries |
| `query_intent` | what question this answers |
| `native_query_or_artifact_ref` | query text or file ref |
| `time_window` | start/end (event time if known) |
| `observed_at` | event/occurrence time if known |
| `retrieved_at` | when fetched |
| `units` | when applicable |
| `metric_type` / `temporality` / `aggregation` | metrics |
| `population` | what entities are included |
| `sampling` | none/known/unknown + notes |
| `coverage` | complete/partial/unknown |
| `freshness` | ok/stale/unknown + age |
| `warnings` | list |
| `confidence_basis` | why we trust this |
| `limitations` | what we cannot conclude |
| `payload_ref` | redacted pointer — not raw secrets |

## Confidence and contradictions

- No data → `UNKNOWN`, not healthy, not zero.
- Conflicting sources → preserve both; explain population/freshness differences; mark unresolved.
- Dry/model evidence must not be labeled `VALIDATED_PROD`.
