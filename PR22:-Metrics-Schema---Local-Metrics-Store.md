# PR22: Metrics Schema + Local Metrics Store

## Goal Summary

Standardize how metrics are defined, emitted, and stored across all services.
This PR introduces a canonical metrics schema and a local metrics store
that supports Phase 1 simulation and recorder-only operation.

Primary goals:
- Consistent metric naming and dimensions
- Deterministic metrics for replay/simulation
- Easy ingestion into dashboards and future backends

## Scope

- Phase 1 & 2 safe
- No external dependencies required
- Local filesystem or S3-backed metrics

## Checklist

- [ ] Define canonical metrics schema (`metrics/schema.py`)
- [ ] Separate counters, gauges, histograms
- [ ] Standard dimensions (service, run_id, market_id)
- [ ] Local metrics writer (JSONL / Parquet)
- [ ] Metrics reader utilities
- [ ] Simulation emits core latency + slippage metrics
- [ ] Recorder emits ingestion + write latency metrics
- [ ] Docs explaining schema and extension rules
- [ ] Sample metrics output committed for reference
