

## Summary
Early project structure risked allowing trading logic to execute during
Phase 1 simulation/recording.

## Impact
Potential for unintended real trades if boundaries were crossed.

## Root Cause
Insufficient separation between simulation, recorder, and trader services.

## Resolution
Introduced explicit phase‑safe entrypoints and guards disallowing execution.

## Preventive Actions
- Phase contracts documented
- Trader requires explicit ENABLE_TRADING flag

## Lessons Learned
Safety boundaries should be enforced by code, not convention.
