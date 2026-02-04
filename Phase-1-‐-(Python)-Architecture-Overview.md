# Phase 1 Architecture Overview
## Simulation / Backtesting (Phase 1A) + Recorder-Only Live Monitoring (Phase 1B)
### Integration Branch: `phase-1`

---

## Purpose

Phase 1 is designed to fully validate the Polymarket Copy Trading Bot **without executing real trades**.

This phase answers two critical questions:

1. **Does the logic work?** (Simulation / Backtesting)
2. **Will it work reliably in real time?** (Recorder-only live monitoring)

Phase 1 uses production-aligned AWS infrastructure while enforcing strict safety guarantees:

- ❌ No private keys in AWS
- ❌ No signing or order execution
- ❌ No on-chain transactions
- ✅ Read-only data ingestion
- ✅ Deterministic, repeatable backtests
- ✅ Production-grade observability

All Phase 1 work is integrated through the **`phase-1` branch**.

---

## Phase 1 Structure

| Subphase | Name | Purpose | Runtime Model |
|--------|------|--------|--------------|
| Phase 1A | Simulation / Backtesting | Validate logic on historical data | Scheduled batch jobs |
| Phase 1B | Recorder-Only Live Monitoring | Validate real-time reliability | Always-on service |

---

## AWS Services Used in Phase 1

| Service | Phase 1A | Phase 1B | Purpose |
|------|--------|--------|--------|
| Amazon ECR | ✅ | ✅ | Store shared Docker image |
| Amazon ECS Fargate | RunTask | Service | Container execution |
| Amazon EventBridge | ✅ | ❌ | Schedule simulations |
| AWS Secrets Manager | ✅ | ✅ | Runtime configuration |
| Amazon CloudWatch | ✅ | ✅ | Logs, metrics, alarms |
| MongoDB Atlas | ✅ | ✅ | Persistent storage |

---

## Phase 1A – Simulation / Backtesting

### Objective

Answer: **“Does the trading logic behave correctly?”**

Simulation mode replays historical trader activity to validate:

- trade detection logic
- aggregation behavior
- sizing / multiplier logic
- data persistence
- error handling

No live data, no execution, no keys.

---

### Phase 1A Architecture

```
EventBridge (schedule)
        ↓
ECS RunTask (Fargate)
        ↓
Docker Image (ECR)
        ↓
Simulation / Backtest Module
        ↓
MongoDB (results)
        ↓
CloudWatch Logs
```

---

### Phase 1A Characteristics

- Deterministic and repeatable
- Safe to run automatically
- Can be scheduled (daily / weekly)
- Produces auditable datasets
- Zero operational risk

---

### Phase 1A Configuration (Example)

```json
{
  "MONGO_URI": "...",
  "RPC_URL": "...",
  "CLOB_HTTP_URL": "https://clob.polymarket.com",
  "USER_ADDRESSES": "0xABC...,0xDEF...",
  "BACKTEST_START": "2025-12-01T00:00:00Z",
  "BACKTEST_END": "2025-12-31T23:59:59Z",
  "EXECUTION_ENABLED": "false"
}
```

---

## Phase 1B – Recorder-Only Live Monitoring

### Objective

Answer: **“Will this system work reliably in real time?”**

Recorder-only mode continuously monitors live trader activity and records observations without executing any trades.

---

### Phase 1B Architecture

```
Live RPC + CLOB APIs
        ↓
ECS Service (Fargate)
        ↓
Recorder Module (Execution Disabled)
        ↓
MongoDB (live observations)
        ↓
CloudWatch Logs + Alarms
```

---

### Phase 1B Characteristics

- Always-on
- Uses same runtime as future execution mode
- Enforces hard execution kill-switch
- Surfaces:
  - lag
  - missed events
  - restart behavior
  - RPC instability

---

### Execution Kill-Switch (Critical)

Phase 1B enforces a **hard safety gate**:

```bash
EXECUTION_ENABLED=false
```

Any function that:
- signs transactions
- approves tokens
- submits orders

**must exit immediately** when execution is disabled.

This guarantee makes Phase 1 safe to run continuously.

---

### Phase 1B Configuration (Example)

```json
{
  "MONGO_URI": "...",
  "RPC_URL": "...",
  "CLOB_HTTP_URL": "https://clob.polymarket.com",
  "USER_ADDRESSES": "0xABC...,0xDEF...",
  "FETCH_INTERVAL": "1",
  "EXECUTION_ENABLED": "false"
}
```

---

## Observability & Health Signals (Phase 1)

Both Phase 1A and Phase 1B rely on CloudWatch for visibility.

### Required Signals

- Startup / shutdown logs
- Error and exception logs
- Recorder heartbeat (every 30–60s):

```
RECORDER_HEARTBEAT ok traders=2 lag_sec=12
```

### Recommended Alarms

- Task crash / restart loops
- Missing heartbeat
- Excessive lag
- Repeated RPC or API failures

---

## Why Phase 1 Uses Production Infrastructure

Phase 1 intentionally mirrors future phases to avoid rework:

| Concern | Phase 1 | Phase 2 |
|------|--------|--------|
| Container runtime | ECS Fargate | ECS Fargate |
| Secrets handling | Secrets Manager | Secrets Manager |
| Logging & alarms | CloudWatch | CloudWatch |
| Storage | MongoDB | MongoDB |
| Execution | Disabled | Enabled |

Phase 2 becomes a **controlled permission change**, not a rewrite.

---

## Phase 1 Completion Criteria

Phase 1 is complete when:

- Simulation jobs run on schedule
- Recorder service runs continuously
- No execution paths are reachable
- MongoDB contains:
  - historical backtest results
  - live observed trader activity
- Alarms fire correctly on failure
- No private keys exist in AWS
- Zero on-chain transactions occur

---

## Promotion After Phase 1

When Phase 1 is validated:

```text
Merge: phase-1 → main
Tag: v0.1-phase1
```

Phase 2 will:
- introduce private key handling
- enable execution paths
- reuse the same AWS infrastructure
