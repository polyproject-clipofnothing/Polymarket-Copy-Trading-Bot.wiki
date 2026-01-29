# AWS Pro Split Architecture -- Cost Estimates

This page provides a **ballpark monthly cost estimate** for running the
"Pro Split Set" AWS architecture:

Monitoring → Strategy → Execution → Storage → Reporting

All numbers are approximate and depend on region, sizing, and usage
patterns.

------------------------------------------------------------------------

## Cost Estimation Philosophy

-   AWS is pay-as-you-go
-   No upfront costs
-   You only pay for what runs
-   Early-stage goal: small, right-sized services

Use the AWS Pricing Calculator for precise numbers.

------------------------------------------------------------------------

## ECS Fargate (Compute)

Used for: - Monitoring Service - Strategy Service - Execution Service

Typical configuration per service: - 2 vCPU - 4 GB RAM - Running 24/7

Estimated: - \$50 -- \$100 per service / month

Three services total: - \$150 -- \$300 per month

------------------------------------------------------------------------

## SQS (Event Queues)

Used for: - Market events - Strategy outputs - Order intents

Estimated: - \$1 -- \$10 per month

------------------------------------------------------------------------

## DynamoDB (State Database)

Used for: - Latest prices - Latest positions - Risk snapshots

Estimated: - \$1 -- \$20 per month

------------------------------------------------------------------------

## S3 (Raw Logs & Audit)

Used for: - Event archives - Execution logs - Daily snapshots

Estimated: - \$5 -- \$10 per month

------------------------------------------------------------------------

## CloudWatch (Logs & Metrics)

Used for: - Container logs - Error tracking - Alarms

Estimated: - \$10 -- \$50 per month

------------------------------------------------------------------------

## Secrets Manager

Used for: - API keys - RPC URLs - Private keys

Estimated: - \$4 -- \$10 per month

Optional: - AWS KMS customer-managed keys: \~\$1 per month

------------------------------------------------------------------------

## Lambda & EventBridge (Scheduling)

Used for: - Daily summary jobs - Health checks - Alert posting

Estimated: - \$5 -- \$15 per month

------------------------------------------------------------------------

## Optional Networking Costs

If using private subnets:

-   NAT Gateway: \~\$30 -- \$60 per month

------------------------------------------------------------------------

## Rough Monthly Total

Low end: - \~\$175 per month

High end: - \~\$415 per month

------------------------------------------------------------------------

## Cost Reduction Strategies

-   Start with 1 ECS service instead of 3
-   Combine Monitoring + Strategy early
-   Use AWS Parameter Store for non-sensitive configs
-   Right-size vCPU and memory
-   Disable dev services when idle
-   Consider Savings Plans later

With optimizations, early-stage cost can be:

-   \$50 -- \$150 per month

------------------------------------------------------------------------

## When to Increase Spend

Increase architecture complexity only when: - Signal quality is
validated - Strategy logic is stable - Dry-run results are consistent -
Small live trading works reliably

------------------------------------------------------------------------

## Summary

The Pro Split Architecture trades higher monthly cost for:

-   Safety
-   Transparency
-   Auditability
-   Scalability

Start small, prove value, then scale.
