
## Summary
GitHub rejected a push due to a committed Terraform provider binary >100MB.

## Impact
PR push failed; history cleanup required.

## Root Cause
`.terraform/` directory was accidentally committed.

## Resolution
Removed provider binaries and updated `.gitignore`.

## Preventive Actions
- Never commit `.terraform/`
- Terraform artifacts treated as ephemeral

## Lessons Learned
Tooling caches must be explicitly excluded from version control.
