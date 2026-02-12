# PR22: Metrics Schema + Artifact Metrics Store

## Summary

Standardizes metrics as artifacts across Phase 1/2-safe services (recorder + simulation).
Introduces canonical metric schema and JSONL writer/reader utilities.

Enables:
- Streamlit dashboards (Option 2)
- Deterministic replay-safe metrics
- Future migration to metrics backend (Option 3)

---

## Canonical Metric Record

{
  "schema_version": 1,
  "metric_name": "events_ingested_total",
  "metric_type": "counter",
  "value": 1,
  "ts": 1770511200,
  "dimensions": {
    "service": "recorder",
    "run_id": "recorder-1770511163",
    "env": "dev"
  }
}

---

## Metric Types

- counter
- gauge
- histogram

---

## Required Dimensions

- service
- run_id
- env

Optional:
- market_id
- stage

---

## Recorder Metrics

- events_ingested_total
- events_written_total
- ingest_latency_ms
- write_latency_ms
- error_total

---

## Simulation Metrics

- events_replayed_total
- replay_duration_ms
- error_total
- artifact_write_latency_ms

---

## Checklist

- [ ] Define canonical metrics schema
- [ ] Implement JSONL writer
- [ ] Implement reader utilities
- [ ] Recorder emits core metrics
- [ ] Simulation emits core metrics
- [ ] Document naming rules
