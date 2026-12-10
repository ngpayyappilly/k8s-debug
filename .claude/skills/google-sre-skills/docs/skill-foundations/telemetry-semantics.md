# Telemetry semantics (signal-aware)

**Version:** 1.0.0  
A storage backend or JSON encoding does **not** determine signal semantics. Inspect kind, representation, schema, population, and pipeline **before** aggregating.

Prefer OpenTelemetry models where applicable; preserve native vendor semantics when not. Do not force lossy universal records.

## Signal kinds and traps

| Signal | Correct analysis | Critical traps |
|--------|------------------|----------------|
| Unstructured logs | Inspect samples; timestamp; multiline; parsers before counts | Keywords ≠ event types; stack traces inflate counts; missing ≠ absence |
| Structured logs | Typed fields, null vs missing, identity, correlation | Schema drift; string vs numeric; duplicates |
| Traces/spans | Span kind, links, sampling, like populations | Span count ≠ request count; child times overlap; missing spans ≠ no calls; sampled ≠ unbiased rates |
| Metrics | Type, unit, temporality, resets, population | Counter resets; averaging percentiles; gauge summed over time; missing vs zero |
| Discrete events | Occurrence vs observation time; dedupe | Event count ≠ incident count; out-of-order |
| Profiles | Sample type/unit; population | Hotspots ≠ exact request timing |
| Topology/config/inventory | Desired vs observed; freshness; edge evidence | Declared ≠ runtime traffic; absent data ≠ absent resource |

## Metrics rules (mandatory)

- Distinguish cumulative vs delta; monotonic counters; gauges; histograms; summaries.
- Reset-aware rates for cumulative counters; do **not** difference delta data again.
- Error ratios: aggregate compatible numerator and denominator first; zero denominator → undefined / no traffic.
- Histograms: aggregate compatible buckets/temporality before quantiles; do **not** average precomputed p95/p99 across series without a supported transform.
- Reject unit/population mismatch and joining labels that multiply series.
- Report resolution, gaps, partial responses, and backend warnings.

## Traces rules (mandatory)

- Inspect sampling (head/tail/adaptive) and selection bias before population claims.
- End-to-end latency from the relevant boundary — not sum of child spans.
- Critical path only when timing/deps support it; inclusive vs exclusive time.
- Do not estimate population error rates from biased samples without a validated estimator.

## Acquisition protocol

1. Hypothesis, scope, customer population, time window  
2. Choose appropriate signal  
3. Inspect schema + small samples + limitations  
4. Define query intent, units, filters, groupings, numerator/denominator  
5. Bounded authorized read using discovered dialect  
6. Validate completeness, alignment, sampling, gaps, duplicates  
7. Correlate via stable IDs (service, trace/span, deploy/change); timestamps aligned  
8. Record findings, uncertainty, alternatives — correlation ≠ causation  

Missing or stale stop-gate evidence blocks live experiment readiness (`chaos-engineering`).

See also: `evidence-contract.md`.
