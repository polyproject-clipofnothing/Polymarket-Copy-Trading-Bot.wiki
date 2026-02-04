# Virtual Workspace Setup (Professional Baseline)

This page describes best practices for setting up an individual
developer workspace for the Polymarket AWS Architecture project.

Goal: Low friction, low cognitive load, high repeatability.

------------------------------------------------------------------------

## Two-Monitor Layout

### Primary Monitor (Work Surface)

-   VS Code / IDE (Split Screen)
-   Terminal
-   File tree
-   Diff views

Rule: If you are typing, it belongs here.

------------------------------------------------------------------------

### Secondary Monitor (Reference Surface)

-   GitHub
-   AWS Console
-   Documentation
-   Slack

Rule: If you are reading, it belongs here.

------------------------------------------------------------------------

## Local Tooling Stack

### Code Editor

-   VS Code

Recommended extensions: - Python - Docker - GitHub Pull Requests -
YAML - Terraform (later) - AWS Toolkit

------------------------------------------------------------------------

### Terminal

-   iTerm2 (macOS)
-   Windows Terminal (Windows)
-   Default terminal (Linux)

Shell: - zsh or bash

------------------------------------------------------------------------

### Git Setup

Verify:

``` bash
git --version
```

Set identity:

``` bash
git config --global user.name "Your Name"
git config --global user.email "youremail@example.com"
```

------------------------------------------------------------------------

### Python Environment Manager

Use one: - pyenv - conda

------------------------------------------------------------------------

### Docker Desktop

Used for: - Local containers - Matching AWS runtime

------------------------------------------------------------------------

### AWS CLI

Verify:

``` bash
aws --version
```

------------------------------------------------------------------------

## Identity & Access Hygiene

### GitHub SSH Keys

``` bash
ssh-keygen -t ed25519
```

Add public key to GitHub account.

------------------------------------------------------------------------

### AWS Named Profile

``` bash
aws configure --profile polymarket-dev
export AWS_PROFILE=polymarket-dev
```

------------------------------------------------------------------------

### Password Manager

Use: - 1Password - Bitwarden - LastPass

Store: - AWS root recovery info - GitHub backup codes - Wallet seeds -
Slack admin info

------------------------------------------------------------------------

## Local Project Folder Structure

    ~/projects/
      polymarket/
        app/
        infra/
        docs/
        scripts/

------------------------------------------------------------------------

## VS Code Workspace File

Create file:

polymarket.code-workspace

``` json
{
  "folders": [
    { "path": "app" },
    { "path": "infra" },
    { "path": "docs" }
  ]
}
```

------------------------------------------------------------------------

## Daily Boot Sequence

1.  Open VS Code
2.  Open workspace file
3.  Open terminal
4.  Pull latest code

``` bash
git pull
```

5.  Check Slack
6.  Start work

------------------------------------------------------------------------

## Environment Variables

-   Commit .env.example
-   Never commit .env

Add to .gitignore:

    .env

------------------------------------------------------------------------

## Logging Discipline

-   Structured logs
-   Meaningful errors
-   No print spam

------------------------------------------------------------------------

## Task Tracking

-   Use GitHub Issues
-   Do not track tasks in Slack

------------------------------------------------------------------------

## Professional Workflow

    Idea
     → GitHub Issue
     → Branch
     → Code
     → Commit
     → PR
     → Review
     → Merge

------------------------------------------------------------------------

## Backups

-   Enable OS backups
-   GitHub is not a backup for local notes

------------------------------------------------------------------------

## Summary

A boring, repeatable workspace beats a fancy one. Consistency enables
speed and reliability.
