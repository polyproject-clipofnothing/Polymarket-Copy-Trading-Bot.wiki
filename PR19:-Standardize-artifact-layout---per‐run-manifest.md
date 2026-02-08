# PR19: Standardize artifact layout + per-run manifest

## Goal
Make artifacts predictable and machine-consumable by enforcing a canonical S3 key layout and writing a `manifest.json` per run.

## Proposed artifact layout
Prefix (already set): `polymarket-copy-bot/`

Within prefix:
- `simulation/<run_id>/replay_summary.json`
- `simulation/<run_id>/manifest.json`
- `recorder/<run_id>/events.jsonl` (optional / future)
- `logs/<run_id>/...` (optional)

## Step-by-step (high level)

### 1) Branch
- `pr-19-artifact-layout-manifest`

### 2) Define a run_id standard
- e.g., `replay-<unix_ts>` or `replay-<iso8601>-<shortsha>`
- Include git commit SHA when possible

### 3) Implement a manifest schema
Create:
- `python/src/services/common/manifest.py` (or similar)

Fields:
- `schema_version`
- `service` (simulation/recorder)
- `run_id`
- `started_at`, `ended_at`, `duration_s`
- `git_sha`
- `config` snapshot (only non-sensitive)
- `artifacts`: map of logical name -> S3 key (or local path)

### 4) Update simulation to write manifest
Update:
- `python/src/services/simulation/...`
Write `manifest.json` next to `replay_summary.json` in object store.

### 5) Update recorder (optional in this PR)
If recorder writes objects, add manifest as well (or leave to PR20).

### 6) Update docs
Create:
- `docs/aws/13-artifact-layout.md`

### 7) Validate
- Run simulation twice
- Confirm S3 keys follow the new structure
- Confirm manifests are present and valid JSON

---

## PR Description

### Summary
- Standardizes S3 object layout for artifacts
- Adds per-run manifest to improve traceability and automation

### Checklist
- [ ] Canonical artifact key layout defined and implemented
- [ ] Simulation writes `manifest.json`
- [ ] Manifest includes run_id, timing, git sha, and artifact keys
- [ ] Docs updated
