
## Summary
Terraform initialization failed due to backend configuration drift and
incorrect execution directory.

## Impact
Infrastructure changes were blocked temporarily.

## Root Cause
Terraform commands were run outside the directory containing configuration.

## Resolution
Standardized Terraform execution from `infra/terraform` and documented backend usage.

## Preventive Actions
- Added backend documentation
- Locked directory conventions

## Lessons Learned
IaC tools are sensitive to execution context and file layout.
