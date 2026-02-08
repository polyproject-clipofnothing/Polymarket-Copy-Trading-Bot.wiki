# PR17: S3 lifecycle + cost controls for artifacts

## Goal
Prevent the artifacts bucket from growing indefinitely by adding **lifecycle rules** (expire old objects, optional transitions).

## Step-by-step (high level)

### 1) Branch
- `pr-17-s3-lifecycle`

### 2) Decide retention policy (dev)
Typical dev defaults:
- Expire artifacts after 14–30 days
- Optionally transition to IA after 7 days

### 3) Add lifecycle rules in Terraform
Create:
- `infra/terraform/s3_lifecycle.tf`

Add lifecycle rules for bucket `aws_s3_bucket.objects`:
- Filter by prefix `polymarket-copy-bot/` (so you can keep other prefixes later)
- Expiration days
- (Optional) noncurrent version expiration if versioning is enabled

### 4) Document policy
Create:
- `docs/aws/11-s3-lifecycle.md`

Include:
- rationale (cost control)
- how to change days per env (future: variables)
- what gets deleted and when

### 5) Validate
- `terraform plan` shows only lifecycle additions
- `terraform apply`
- Confirm in S3 console: Lifecycle rules present

---

## PR Description

### Summary
- Adds lifecycle rules to artifacts bucket to control storage growth

### Checklist
- [ ] Lifecycle rules apply to `polymarket-copy-bot/` prefix
- [ ] Retention days documented
- [ ] Plan/apply succeeds
- [ ] Rules visible in AWS console
