# AWS Mapping for Polymarket Copy-Trading Bot

This document maps the repository structure of the
Polymarket-Copy-Trading-Bot to a scalable AWS architecture.

------------------------------------------------------------------------

## Repo Overview

The repository contains two implementations:

-   `rust/` -- High-performance single-binary copy trading bot
-   `python/` -- Feature-rich bot with persistence, research tools, and
    MongoDB support

Both follow the same conceptual flow:

**Monitor → Analyze → Decide → Execute → Track**

------------------------------------------------------------------------

## High-Level AWS Architecture

Data Sources → Ingestion → Strategy → Execution → Reporting

Core principle: - Monitoring, decision-making, and execution are
separated - Only the Execution service is allowed to place trades

------------------------------------------------------------------------

## Rust Bot → AWS Mapping

**Recommended Service** - ECS Fargate (always-on service)

**Supporting Services** - AWS Secrets Manager (API keys, RPC
endpoints) - CloudWatch Logs & Alarms - Optional: S3 for append-only
logs

**Layer Mapping** - Data + Strategy + Execution: inside Rust container -
Observability: CloudWatch - Audit: CloudWatch + S3

**Use Case** - Fastest path to production - Simple deployment - Best for
early phases

------------------------------------------------------------------------

## Python Bot → AWS Mapping

### Option A --- Single Service

-   ECS Fargate running Python bot
-   MongoDB Atlas or AWS DocumentDB for persistence
-   Secrets Manager for keys
-   CloudWatch for logs

### Option B --- Split Services (Professional Architecture)

**Monitoring / Ingestion** - ECS Fargate or Lambda - Publishes events to
SQS

**Strategy** - ECS Fargate workers - Consumes events from SQS - Produces
order_intent messages

**Execution** - Separate ECS Fargate service - Reads order_intent
queue - Only component allowed to trade

**Storage** - S3: raw events - DynamoDB or Postgres: latest state -
MongoDB: historical trades / analytics

**Observability** - CloudWatch Logs - Slack daily summary via scheduled
Lambda

------------------------------------------------------------------------

## Recommended Phased Deployment

### Phase 1 -- Recorder Only

-   Collect and store data
-   Slack alerts only

### Phase 2 -- Signal Only

-   Generate opportunities
-   No execution

### Phase 3 -- Dry Run Execution

-   Simulate trades

### Phase 4 -- Limited Live Execution

-   Small caps
-   Circuit breakers
-   Kill switch

### Phase 5 -- Scale

-   More markets
-   More workers
-   Advanced models

------------------------------------------------------------------------

## Security Principles

-   No shared private keys
-   Secrets stored in AWS Secrets Manager
-   Least-privilege IAM roles
-   Separate AWS accounts for dev and prod
-   CloudTrail enabled

------------------------------------------------------------------------

## Repo-to-AWS Workflow

-   Infrastructure defined with Terraform or AWS CDK
-   GitHub Actions deploys on merge
-   PR reviews required for changes

------------------------------------------------------------------------

## Summary

This architecture enables transparent, auditable, and scalable
automation while minimizing risk and preventing single points of
failure.
