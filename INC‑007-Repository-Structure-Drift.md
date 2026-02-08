
## Summary
Infrastructure and AWS docs lived under `python/`, blurring responsibility boundaries.

## Impact
Cognitive load and tooling confusion.

## Root Cause
Repo structure evolved organically without enforced conventions.

## Resolution
Moved `infra/` and `docs/` to repo root.

## Preventive Actions
- Defined repo layout contract
- Future PRs follow structure guidelines

## Lessons Learned
Clear repo structure accelerates onboarding and reduces errors.
