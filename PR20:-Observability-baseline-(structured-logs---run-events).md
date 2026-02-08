
## Goal
Improve debuggability and ops readiness by standardizing run start/end/error events and optionally enabling structured (JSON) logging.

## Step-by-step (high level)

### 1) Branch
- `pr-20-observability-baseline`

### 2) Define a minimal event schema
Create:
- `python/src/observability/events.py`

Events:
- `run_start`
- `run_end`
- `run_error`

Fields:
- `service`
- `run_id`
- `ts`
- `level`
- `message`
- `context` (dict)

### 3) Implement structured logger toggle
Update logger util:
- `python/src/utils/logger.py` (or similar)
Support env:
- `LOG_FORMAT=json|text` (default text)

### 4) Emit events in services
Update:
- simulation service
- recorder service
Emit run_start/run_end with durations and artifact keys
Emit run_error on exceptions (include stack trace)

### 5) Document
Create:
- `docs/aws/14-observability.md`

Include:
- how to enable JSON logs
- where logs live locally
- how logs map to CloudWatch later (Phase 2+)

### 6) Validate
- Run simulation and recorder
- Confirm consistent start/end logs
- Force an error and confirm run_error is emitted

---

## PR Description

### Summary
- Adds baseline observability hooks and consistent run events
- Adds optional JSON log formatting for easier ingestion later

### Checklist
- [ ] run_start/run_end/run_error events implemented
- [ ] Services emit events consistently
- [ ] JSON logging toggle works
- [ ] Docs added
