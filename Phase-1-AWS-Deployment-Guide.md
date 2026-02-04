# Phase 1 AWS Deployment Guide
## Simulation (Phase 1A) + Recorder-Only (Phase 1B)
### Integration Branch: `phase-1`

> **Purpose**
>
> This document defines the Phase 1 architecture and workflow for deploying the Polymarket Copy Trading Bot on AWS using:
>
> - **Phase 1A:** Simulation / Backtesting (scheduled, historical)
> - **Phase 1B:** Recorder-Only Live Monitoring (real-time, no execution)
>
> **Branching model:** `phase-1` is the integration branch for all Phase 1 work.
>
> ⚠️ **No private keys. No live trading. No order execution.**

---

## Table of Contents

1. [Branching & GitHub Workflow](#1-branching--github-workflow)
2. [Phase 1A – Simulation / Backtesting](#2-phase-1a--simulation--backtesting)
3. [Phase 1B – Recorder-Only Live Monitoring](#3-phase-1b--recorder-only-live-monitoring)
4. [AWS Resources Overview](#4-aws-resources-overview)
5. [Environment Variables & Secrets](#5-environment-variables--secrets)
6. [CI/CD Strategy](#6-cicd-strategy)
7. [Phase 1 Completion Criteria](#7-phase-1-completion-criteria)
8. [Promotion to Main Branch](#8-promotion-to-main-branch)

---

## 1. Branching & GitHub Workflow

### Branch Strategy

| Branch | Purpose |
|------|--------|
| `main` | Stable, tagged releases only |
| `phase-1` | **Integration branch for Phase 1 (safe / non-executing)** |
| `feature/*` | Small, focused changes (merged into `phase-1` via PR) |
| `phase-2` (future) | Execution-enabled integration branch |

### One-time Setup (If you already have `phase-1`, skip to Step B)

#### Step A — Create `phase-1` integration branch

```bash
git checkout main
git pull
git checkout -b phase-1
git push -u origin phase-1
```

#### Step B — Branch protection (recommended)

In GitHub:
- Settings → Branches → Add rule
- Protect `phase-1` and `main`
- Require PRs
- Block force pushes
- (Optional) Require CI checks

### Day-to-day workflow

1. Create a feature branch **from `phase-1`**
2. Make changes + commit
3. Open a PR into `phase-1`
4. Merge after review
5. Deploy from `phase-1` for Phase 1 testing

---

## 2. Phase 1A – Simulation / Backtesting

### Objective
Answer: **“Does the logic work?”**

- Uses historical data
- Runs as scheduled ECS tasks
- Produces repeatable, auditable results
- No signing, no execution

---

### Step 1 — Create Phase 1A Feature Branch (from `phase-1`)

```bash
git checkout phase-1
git pull
git checkout -b feature/phase1a-simulation-aws
```

---

### Step 2 — Add Container Support

#### `.dockerignore`

```
.git
.env
__pycache__
*.pyc
venv
.venv
logs
dist
build
```

#### `Dockerfile` (repo root)

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
 && rm -rf /var/lib/apt/lists/*

COPY python/requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

COPY python /app/python
WORKDIR /app/python

# ECS can override this CMD for simulation vs recorder
CMD ["python", "-m", "src.main"]
```

---

### Step 3 — Simulation Entrypoint (Recommended)

Create a wrapper script:

```
python/src/scripts/phase1/simulate.py
```

Responsibilities:
- Read environment variables (`BACKTEST_START`, `BACKTEST_END`)
- Invoke repository simulation/backtest logic
- Write results to MongoDB and/or S3

> If your repo already has a simulation command/module, this wrapper can simply call it.

---

### Step 4 — Commit + Push Feature Branch

```bash
git add .
git commit -m "Phase 1A: Docker + simulation entrypoint"
git push -u origin feature/phase1a-simulation-aws
```

---

### Step 5 — Open PR → `phase-1`

PR title: `Phase 1A - Simulation/Backtesting on AWS`  
PR checklist:
- [ ] No private keys added
- [ ] Simulation runs without execution paths
- [ ] Outputs persist (Mongo and/or S3)
- [ ] Logs are readable in CloudWatch

Merge the PR into `phase-1`.

---

### Step 6 — AWS (Phase 1A)

**Services Used**
- ECR
- ECS Fargate (RunTask)
- EventBridge (schedule)
- CloudWatch Logs
- Secrets Manager
- MongoDB Atlas (recommended)

#### Step 6.1 — Secrets Manager (simulation config)

Secret name:

```
polymarket/phase1a/sim-env
```

Example JSON:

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

#### Step 6.2 — ECS Task Definition (Phase 1A)

- Launch type: Fargate
- Log group: `/ecs/polymarket-phase1a`
- Inject secrets from `polymarket/phase1a/sim-env`
- Command override:

```bash
python -m src.scripts.phase1.simulate
```

#### Step 6.3 — EventBridge Schedule

- Create rule (daily/weekly)
- Target: ECS RunTask for the Phase 1A task definition

#### Step 6.4 — Validate

- Run task once manually
- Confirm:
  - simulation completes
  - Mongo/S3 updated
  - no execution/signing attempted

---

## 3. Phase 1B – Recorder-Only Live Monitoring

### Objective
Answer: **“Will this work reliably in real time?”**

- Always-on service
- Live polling
- Writes observations only
- Zero trade execution

---

### Step 1 — Create Phase 1B Feature Branch (from `phase-1`)

```bash
git checkout phase-1
git pull
git checkout -b feature/phase1b-recorder-only
```

---

### Step 2 — Add Execution Kill-Switch

Environment variable:

```bash
EXECUTION_ENABLED=false
```

**Rule:** Any function that:
- signs transactions
- approves tokens
- submits orders

must exit immediately when execution is disabled.

> Enforce this in the narrowest place possible (the trade executor / order submission module).

---

### Step 3 — Add Heartbeat Logging (Ops)

Emit a log every 30–60 seconds:

```
RECORDER_HEARTBEAT ok traders=2 lag_sec=12
```

Used for CloudWatch alarms.

---

### Step 4 — Commit + Push Feature Branch

```bash
git add .
git commit -m "Phase 1B: recorder-only mode + execution kill-switch"
git push -u origin feature/phase1b-recorder-only
```

---

### Step 5 — Open PR → `phase-1`

PR title: `Phase 1B - Recorder-only live monitoring (no execution)`  
PR checklist:
- [ ] Executor paths blocked when `EXECUTION_ENABLED=false`
- [ ] No private key required
- [ ] Heartbeat log present
- [ ] Recorder writes to Mongo

Merge the PR into `phase-1`.

---

### Step 6 — AWS (Phase 1B)

#### Step 6.1 — Secrets Manager (recorder config)

Secret name:

```
polymarket/phase1b/rec-env
```

Example JSON:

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

#### Step 6.2 — ECS Task Definition (Phase 1B)

- Log group: `/ecs/polymarket-phase1b`
- Inject secrets from `polymarket/phase1b/rec-env`

Command (typical):

```bash
python -m src.main
```

> If you have a dedicated recorder module (recommended), set the command to that module instead.

#### Step 6.3 — ECS Service

- Desired tasks: 1
- Restart on failure: default ECS behavior
- (Phase 1 simplicity) Assign public IP: ON

#### Step 6.4 — Monitoring + Alarms

Create CloudWatch alarms for:
- Errors/exceptions in logs
- Missing heartbeat for X minutes
- (Optional) lag exceeds threshold

---

## 4. AWS Resources Overview

| Service | Purpose |
|------|------|
| ECR | Container registry |
| ECS Fargate | Simulation jobs + recorder service |
| EventBridge | Scheduled backtests |
| Secrets Manager | Configuration |
| CloudWatch | Logs + alarms |
| MongoDB Atlas | Persistent storage |

---

## 5. Environment Variables & Secrets

### Phase 1A (simulation)
- `MONGO_URI`
- `RPC_URL` (if required)
- `CLOB_HTTP_URL`
- `USER_ADDRESSES`
- `BACKTEST_START`
- `BACKTEST_END`
- `EXECUTION_ENABLED=false`

### Phase 1B (recorder-only)
- `MONGO_URI`
- `RPC_URL`
- `CLOB_HTTP_URL`
- `USER_ADDRESSES`
- `FETCH_INTERVAL`
- `EXECUTION_ENABLED=false`

> **Phase 1 rule:** Do not store `PRIVATE_KEY` in AWS.

---

## 6. CI/CD Strategy (Recommended)

- PR → `phase-1`: build container (optional but recommended)
- Merge to `phase-1`: push image to ECR
- Promote to `main`: tagged Phase 1 release

GitHub Actions with AWS OIDC is recommended (avoid static AWS keys).

---

## 7. Phase 1 Completion Criteria

- Simulation jobs run on schedule
- Recorder runs continuously
- MongoDB populated with:
  - backtest results
  - live observed activity
- Heartbeat and error alarms active
- No private keys in AWS
- Zero on-chain transactions

---

## 8. Promotion to Main Branch

When stable:

```text
PR: phase-1 → main
Tag: v0.1-phase1
```

Phase 2 will:
- introduce signing
- enable execution
- reuse the same ECS infrastructure
