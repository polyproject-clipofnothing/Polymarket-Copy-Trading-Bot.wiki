

## Goal Summary

Provide a real-time and historical visualization layer for Phase 1 & Phase 2 data.
This dashboard enables monitoring trader activity, market trends, and system behavior
using interactive charts (including candlestick-style views) without requiring
production-grade observability infrastructure.

Primary goals:
- Visualize recorder, simulation, and strategy outputs
- Enable exploratory analysis for strategy development
- Lay groundwork for future migration to Grafana/Superset

## Scope

- Streamlit-based UI
- Reads from local files and/or S3 artifacts
- Read-only (no control plane actions)

## Checklist

- [ ] Create Streamlit app scaffold (`dashboard/app.py`)
- [ ] Load recorder events from local/S3 object store
- [ ] Load simulation and strategy artifacts
- [ ] Candlestick-style charts for markets
- [ ] Trader activity timelines
- [ ] Filters: market, trader, time range
- [ ] Metrics panels (latency, throughput, fill rate – Phase 1 safe)
- [ ] README with local run instructions
- [ ] Verified against Phase 1 & Phase 2 data only
