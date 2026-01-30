# Phase 1 --- Recorder Only (Python Bot + AWS + Workflow)

> Goal: Build a trusted, always-on recorder that observes Polymarket +
> blockchain activity, normalizes what it sees, and stores it
> immutably.\
> No trading. No private keys. No execution.

------------------------------------------------------------------------

## 1) How GETTING_STARTED Maps to Phase 1

| Component          | Original Bot Guide | Phase 1 Version             |
|------------------|-------------------|-----------------------------|
| MongoDB           | Primary DB        | Replaced by S3 + DynamoDB   |
| Wallet Address    | Required          | Optional / Not Used         |
| Private Key       | Required          | NOT ALLOWED                 |
| RPC Endpoint      | Required          | Required (Read-only)        |
| Trader Addresses  | Required          | Required                    |
| python -m src.main| Starts trader bot | Starts recorder-only mode   |

------------------------------------------------------------------------

## 2) Phase 1 Environment Variables

Stored in AWS Secrets Manager (not .env files):

    APP_MODE=recorder

    RPC_URL=...
    CLOB_HTTP_URL=https://clob.polymarket.com
    USER_ADDRESSES=0xABC...,0xDEF...

    S3_BUCKET=pm-raw-events-prod

    DDB_MARKETS_TABLE=markets_latest
    DDB_TRADERS_TABLE=traders_latest
    DDB_HEALTH_TABLE=system_health

NOT ALLOWED in Phase 1:

    PRIVATE_KEY
    PROXY_WALLET
    USDC_CONTRACT_ADDRESS

------------------------------------------------------------------------

## 3) Recorder Mode (Code Behavior)

In src/main.py:

-   Read APP_MODE
-   If recorder → start RecorderService
-   Else → start trading bot

RecorderService:

-   Calls Polymarket API
-   Calls Polygon RPC (read-only)
-   Observes trader activity
-   Normalizes events
-   Writes raw events → S3
-   Updates latest state → DynamoDB
-   Emits heartbeat

------------------------------------------------------------------------

## 4) Local Developer Workflow

``` bash
cd ~/dev/polyproject
git clone git@github.com:polyproject-clipofnothing/Polymarket-Copy-Trading-Bot.git
cd Polymarket-Copy-Trading-Bot
code .
git checkout -b phase1/recorder
cd python
APP_MODE=recorder python -m src.main
```

Commit:

``` bash
git add .
git commit -m "Phase 1: add recorder-only mode"
git push -u origin phase1/recorder
```

Open PR → Review → Merge

------------------------------------------------------------------------

## 5) Phase 1 AWS Architecture

    Polymarket / RPC
            ↓
    ECS Fargate (Recorder)
            ↓
    S3 (raw events)
            ↓
    DynamoDB (latest state)

    Recorder → CloudWatch Logs → Alarms
    Recorder → Slack (optional)

------------------------------------------------------------------------

## 6) AWS Setup

### Step 1 --- S3 Bucket

    pm-raw-events-prod

### Step 2 --- DynamoDB Tables

-   markets_latest (PK: market_id)
-   traders_latest (PK: trader_address, SK: market_id)
-   system_health (PK: component)

### Step 3 --- Secrets Manager

Secret name:

    polymarket/phase1

### Step 4 --- ECR Repo

    pm-phase1-recorder

### Step 5 --- Dockerfile

python/Dockerfile

``` dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY src src
CMD ["python","-m","src.main"]
```

### Step 6 --- ECS Task Definition

CPU: 0.5 vCPU\
Memory: 1GB

Env:

    APP_MODE=recorder
    S3_BUCKET=pm-raw-events-prod
    DDB_MARKETS_TABLE=markets_latest
    DDB_TRADERS_TABLE=traders_latest
    DDB_HEALTH_TABLE=system_health

Secrets:

-   RPC_URL
-   CLOB_HTTP_URL
-   USER_ADDRESSES

Logs:

    /ecs/pm-phase1-recorder

### Step 7 --- IAM Permissions

Allow:

-   s3:PutObject
-   dynamodb:PutItem
-   dynamodb:UpdateItem
-   secretsmanager:GetSecretValue
-   logs:\*

### Step 8 --- ECS Service

Desired tasks: 1\
Public IP: enabled

------------------------------------------------------------------------

## 7) Health & Alarms

-   ECS RunningTaskCount \< 1
-   Log filter: ERROR
-   Missing heartbeat 5 minutes

------------------------------------------------------------------------

## 8) Validation Checklist

-   ECS task running
-   Logs visible
-   S3 objects created
-   DynamoDB updating
-   No execution logs
-   No private keys stored

------------------------------------------------------------------------

## 9) One-Sentence Summary

Phase 1 runs the Python bot in recorder-only mode on ECS, using
read-only RPC + Polymarket APIs, writing immutable raw events to S3 and
latest state to DynamoDB, with full observability and zero trading
capability.
