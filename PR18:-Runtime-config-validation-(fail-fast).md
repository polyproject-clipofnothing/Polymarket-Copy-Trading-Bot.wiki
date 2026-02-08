# PR18: Runtime config validation (fail fast)

## Goal
Make Phase 1 services fail fast with clear errors if required environment variables are missing or invalid (especially for S3 ObjectStore).

## Step-by-step (high level)

### 1) Branch
- `pr-18-runtime-config-validation`

### 2) Add a central validator module
Create:
- `python/src/config/validate.py`

Include functions like:
- `validate_object_store_config()`
- `require_env(name: str) -> str`
- validate that if `OBJECT_STORE_BACKEND=s3` then:
  - `AWS_REGION` is set
  - `S3_OBJECT_BUCKET` is set
  - `S3_OBJECT_PREFIX` is set (and normalized)

### 3) Wire validators into entrypoints
Update:
- `python/src/services/simulation/simulation_service.py`
- `python/src/services/recorder/recorder_service.py` (if it writes objects)
Call validation at startup before doing work.

### 4) Improve error messages
- Print a clear, single-line summary of what is missing
- Exit with non-zero code (e.g., return 2)

### 5) Add docs
Create:
- `docs/aws/12-runtime-config.md`
Include:
- env vars for local and S3 backends
- common failure cases and fixes

### 6) Validate
Run locally:
- with missing vars (should fail fast)
- with correct vars (should run)

---

## PR Description

### Summary
- Adds centralized runtime configuration validation
- Prevents confusing runtime errors by failing early with actionable messages

### Checklist
- [ ] Validation module added
- [ ] Simulation and recorder call validators at startup
- [ ] Missing S3 env vars cause fast failure with clear message
- [ ] Normal runs unchanged
