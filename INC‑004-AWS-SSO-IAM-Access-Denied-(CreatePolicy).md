
## Summary
Terraform failed to create an IAM policy due to SSO permission restrictions.

## Impact
Blocked infrastructure deployment using Terraform‑managed IAM.

## Root Cause
SSO permission set lacked `iam:CreatePolicy`, which is intentionally restricted.

## Resolution
Pivoted to best practice: SSO inline policies for human access.

## Preventive Actions
- Documented SSO vs IAM responsibilities
- CI roles will handle IAM in future PRs

## Lessons Learned
Human access and automation access should be separated.
