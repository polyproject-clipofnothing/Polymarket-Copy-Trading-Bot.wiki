

## Summary
Running Phase 1 services from the repository root caused Python module
resolution failures due to an incorrect execution context.

## Impact
Local execution failed with `ModuleNotFoundError`, blocking validation
of simulation and recorder services.

## Timeline
- User ran `python -m scripts.run_simulation` from repo root
- Python could not locate `scripts` module
- Issue identified as working‑directory mismatch

## Root Cause
Python package root is `python/`, but commands were executed from repo root,
breaking import resolution.

## Resolution
Standardized execution:
```
cd python
python -m scripts.run_simulation
```

## Preventive Actions
- Document execution context clearly
- Future containerization will enforce working directory

## Lessons Learned
Execution context is part of system design, not an afterthought.
