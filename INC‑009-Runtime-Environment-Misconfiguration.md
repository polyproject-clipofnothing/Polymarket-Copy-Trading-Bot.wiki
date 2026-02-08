
## Summary
Services failed due to missing or inconsistent environment variables.

## Impact
Confusing runtime failures during testing.

## Root Cause
Lack of centralized configuration validation.

## Resolution
Planned runtime validation layer (PR18).

## Preventive Actions
- Fail‑fast config validation
- Clear error messages

## Lessons Learned
Misconfiguration is the most common production failure mode.
