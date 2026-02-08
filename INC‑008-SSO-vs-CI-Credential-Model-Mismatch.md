
## Summary
Attempted to reuse SSO credentials for CI automation.

## Impact
Automation was blocked and insecure by design.

## Root Cause
SSO is for humans; CI requires role‑based OIDC authentication.

## Resolution
Planned GitHub Actions OIDC role (PR16).

## Preventive Actions
- Separated human and machine auth models
- Documented access patterns

## Lessons Learned
Identity design is a first‑class architecture decision.
