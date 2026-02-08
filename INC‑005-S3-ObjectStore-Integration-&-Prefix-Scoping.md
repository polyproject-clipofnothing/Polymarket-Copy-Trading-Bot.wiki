
## Summary
Initial S3 permissions were overly broad, granting full bucket access.

## Impact
Security risk and violation of least‑privilege principles.

## Root Cause
Bucket‑wide object permissions instead of prefix‑scoped access.

## Resolution
Implemented prefix‑restricted SSO inline policy.

## Preventive Actions
- Documented canonical prefix layout
- Enforced prefix‑only access

## Lessons Learned
Object stores require strict namespace discipline.
