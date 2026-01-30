# Phase 1 --- Recorder Only

Phase 1 exists to answer a single question:

**Can we reliably observe the world and store what we see?**

No trading. No strategies. No money at risk.

------------------------------------------------------------------------

## Purpose

Phase 1 builds a trusted data foundation for all future automation.\
If this phase is correct and stable, later phases become dramatically
easier and safer.

------------------------------------------------------------------------

## What Phase 1 DOES

### Monitor External Signals

Examples: - Polymarket market prices - Order books and liquidity -
Trader wallet activity - Reference lines (sportsbooks) - Blockchain
state (balances, fills, events)

Goal: - Observe frequently - Timestamp everything - Normalize inputs

------------------------------------------------------------------------

### Normalize Data

All inputs are converted into a common schema.

Example:

``` json
{
  "event_type": "market_price_update",
  "source": "polymarket",
  "market_id": "XYZ123",
  "price_yes": 0.54,
  "price_no": 0.46,
  "liquidity": 12000,
  "timestamp": "2026-01-29T17:10:33Z"
}
```

------------------------------------------------------------------------

### Persist Raw Events (Immutable)

-   Every event is written unchanged
-   Nothing is overwritten
-   Enables replay, backtesting, and debugging

------------------------------------------------------------------------

### Maintain Latest State

A separate store tracks the most recent values:

-   Latest price per market
-   Latest trader position
-   Latest liquidity
-   Last update time

------------------------------------------------------------------------

### Health Monitoring

Record system health:

-   Is ingestion running?
-   Error rates
-   Last heartbeat time
-   Events per minute

------------------------------------------------------------------------

### Optional Slack Alerts

-   Recorder started / stopped
-   Data source unreachable
-   Large price movement

------------------------------------------------------------------------

## What Phase 1 Does NOT Do

-   No strategy logic
-   No sizing
-   No order intents
-   No execution
-   No wallets
-   No private keys

If Phase 1 touches money, something is wrong.

------------------------------------------------------------------------

## AWS Services Used

### Compute

-   ECS Fargate

### Queue (Optional)

-   SQS

### Storage

-   S3 (raw events)
-   DynamoDB (latest state)

### Secrets

-   AWS Secrets Manager

### Observability

-   CloudWatch Logs
-   CloudWatch Alarms

### Optional

-   Lambda (daily summary)
-   EventBridge Scheduler

------------------------------------------------------------------------

## Data Flow

External Source\
↓\
Recorder (ECS)\
↓\
Normalize Event\
↓\
SQS (optional)\
↓\
S3 (raw log)\
↓\
DynamoDB (latest state)

Parallel: Recorder → CloudWatch Logs → Alarms\
Recorder → Slack

------------------------------------------------------------------------

## Suggested Repo Structure

    /recorder
      /connectors
        polymarket.py
        sportsbook.py
        chain.py
      normalizer.py
      state_writer.py
      health.py

------------------------------------------------------------------------

## Example DynamoDB Tables

### markets_latest

| market_id \| price_yes \| price_no \| liquidity \| last_seen \|

### traders_latest

| trader_address \| market_id \| position \| size \| last_seen \|

### system_health

| component \| status \| last_heartbeat \|

------------------------------------------------------------------------

## Success Criteria

-   Recorder runs continuously for days
-   No silent crashes
-   Data continuously written to S3
-   Latest tables update correctly
-   Team can query historical prices
-   Team trusts the data

------------------------------------------------------------------------

## One-Sentence Summary

Phase 1 builds an always-on recorder that observes the world, normalizes
what it sees, and stores it immutably.
