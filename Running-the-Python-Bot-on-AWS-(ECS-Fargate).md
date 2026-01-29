# Running the Python Bot on AWS (ECS Fargate)

This guide explains how to run the bot using the command:

python -m src.main

Using the following AWS services:

-   ECR (Elastic Container Registry)
-   ECS Fargate
-   AWS Secrets Manager
-   CloudWatch Logs & Alarms

------------------------------------------------------------------------

## Prerequisites

-   AWS account
-   AWS CLI installed and configured
-   Docker installed
-   Choose an AWS region

Optional but recommended: - Create AWS Budget with alerts

------------------------------------------------------------------------

## Step 1 -- Add Dockerfile

Create file: `python/Dockerfile`

``` dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY src /app/src

CMD ["python", "-m", "src.main"]
```

------------------------------------------------------------------------

## Step 2 -- Create ECR Repository

``` bash
aws ecr create-repository --repository-name polymarket-bot
```

Login:

``` bash
aws ecr get-login-password --region REGION | docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com
```

Build & Push:

``` bash
docker build -t polymarket-bot:latest ./python
docker tag polymarket-bot:latest ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/polymarket-bot:latest
docker push ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/polymarket-bot:latest
```

------------------------------------------------------------------------

## Step 3 -- Store Secrets

AWS Console → Secrets Manager → Store New Secret

Example keys:

-   PRIVATE_KEY
-   RPC_URL
-   MONGO_URI
-   USER_ADDRESSES

Name secret:

    polymarket-bot/prod

------------------------------------------------------------------------

## Step 4 -- Create CloudWatch Log Group

Name:

    /ecs/polymarket-bot

------------------------------------------------------------------------

## Step 5 -- Create ECS Cluster

ECS → Create Cluster → Networking Only (Fargate)

Name:

    polymarket-cluster

------------------------------------------------------------------------

## Step 6 -- Create Task Definition

-   Launch type: Fargate
-   CPU: 0.5 vCPU
-   Memory: 1--2 GB

Container:

-   Name: polymarket-bot
-   Image: ECR image URL
-   Logging: awslogs → /ecs/polymarket-bot

Secrets:

-   Map from Secrets Manager → environment variables

------------------------------------------------------------------------

## Step 7 -- Create ECS Service

-   Desired tasks: 1
-   Public IP: Enabled
-   No inbound ports

------------------------------------------------------------------------

## Step 8 -- Verify

-   ECS Task shows RUNNING
-   Logs appear in CloudWatch

------------------------------------------------------------------------

## Step 9 -- Add Alarms

-   RunningTaskCount \< 1
-   Error keywords in logs

------------------------------------------------------------------------

## Step 10 -- Updating Code

1.  Build new image
2.  Push to ECR
3.  Create new task revision
4.  Update ECS service

------------------------------------------------------------------------

## Recommended V1 Sizing

-   0.5 vCPU
-   1--2 GB RAM
-   1 Task

------------------------------------------------------------------------

## Safety Notes

-   Start with small wallet balance
-   Consider paper trading mode
-   Never commit secrets

------------------------------------------------------------------------

## Summary

This setup runs the bot continuously, restarts on crash, stores secrets
securely, and provides logs and alarms.
