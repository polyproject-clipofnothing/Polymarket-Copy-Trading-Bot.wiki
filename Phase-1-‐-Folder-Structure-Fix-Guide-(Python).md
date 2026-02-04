# Phase 1 Folder Structure Fix Guide (Python)

## Purpose

This guide explains how to correct the Python folder structure to safely support **Phase 1: Recorder-Only** development.

Goals:
- Isolate live trading code
- Prevent accidental trade execution
- Create clean, predictable entry points
- Prepare the repo for simulation and live trading later
- Eliminate repo noise (`__pycache__`, temp files)

---

## Phase 1 Design Principles

- Recorder logic must **never execute trades**
- Trading logic must be **explicitly isolated**
- `src/` contains importable library code only
- `scripts/` contains execution entry points
- Folder boundaries act as **contracts**

---

## Step 0 — Create a Phase 1 Branch

All Phase 1 work should be done on a dedicated branch.

```bash
git checkout -b phase-1/python-recorder-structure
```

---

## Step 1 — Remove `__pycache__` and Prevent Future Commits

### Add to `.gitignore` (repo root)

```gitignore
# Python bytecode
__pycache__/
*.pyc
*.pyo

# Virtual environments
.venv/
venv/

# Tooling caches
.pytest_cache/
.mypy_cache/
.ruff_cache/

# OS junk
.DS_Store
```

### Remove already tracked cache files

```bash
git rm -r --cached python/src/__pycache__ || true
git rm -r --cached python/src/services/__pycache__ || true
```

---

## Step 2 — Create Phase-Separated Service Folders

Create explicit boundaries inside `python/src/services`.

```bash
mkdir -p python/src/services/trader
mkdir -p python/src/services/recorder/sources
mkdir -p python/src/services/recorder/sinks
```

Add package markers:

```bash
touch python/src/services/trader/__init__.py
touch python/src/services/recorder/__init__.py
touch python/src/services/recorder/sources/__init__.py
touch python/src/services/recorder/sinks/__init__.py
```

---

## Step 3 — Move Trading Code into `services/trader`

Move existing live-trading files:

```bash
git mv python/src/services/trade_executor.py python/src/services/trader/trade_executor.py
git mv python/src/services/trade_monitor.py python/src/services/trader/trade_monitor.py
```

This explicitly quarantines trade execution logic.

---

## Step 4 — Create Recorder Scaffolding (Phase 1)

Create empty recorder files:

```bash
touch python/src/services/recorder/recorder_service.py
touch python/src/services/recorder/sources/polymarket_source.py
touch python/src/services/recorder/sinks/local_sink.py
touch python/src/services/recorder/sinks/s3_sink.py
```

These files will contain **read-only data ingestion and storage logic only**.

---

## Step 5 — Update Imports After File Moves

Search for old imports:

```bash
grep -R "services.trade_executor" -n python/src || true
grep -R "services.trade_monitor" -n python/src || true
```

Update imports to:

```python
from services.trader.trade_executor import ...
from services.trader.trade_monitor import ...
```

---

## Step 6 — Add a Recorder Entry Point Script

Create the Phase 1 runner:

```bash
touch python/scripts/run_recorder.py
```

Add the following code:

```python
from services.recorder.recorder_service import RecorderService

def main():
    RecorderService().run()

if __name__ == "__main__":
    main()
```

---

## Step 7 — Stub the Recorder Service

Edit `python/src/services/recorder/recorder_service.py`:

```python
class RecorderService:
    def run(self):
        print("RecorderService running (Phase 1 scaffold).")
```

This ensures Phase 1 can run safely without touching trade logic.

---

## Step 8 — Neutralize `src/main.py`

To avoid accidental execution of trading code, update `python/src/main.py`:

```python
def main():
    raise RuntimeError(
        "Do not run src/main.py directly. "
        "Use: python -m scripts.run_recorder"
    )

if __name__ == "__main__":
    main()
```

(Alternatively, remove the file if unused.)

---

## Step 9 — Add a Services Contract Document

Create:

```bash
touch python/src/services/README.md
```

Add:

```md
# Services Folder Contract

## recorder/
Phase 1 recorder-only logic.
- Must NOT import from `services/trader/`
- Must NOT execute trades
- May read from APIs and write to storage (local/S3)

## trader/
Live trading logic.
- Executes trades
- Not used during Phase 1

## Future: simulation/
Replay recorded data without live API calls.
```

---

## Step 10 — Sanity Check

From the `python/` directory:

```bash
python -m scripts.run_recorder
```

Expected output:

```text
RecorderService running (Phase 1 scaffold).
```

---

## Step 11 — Commit and Push

```bash
git add .
git commit -m "chore: phase-separate services and scaffold recorder (phase 1)"
git push -u origin phase-1/python-recorder-structure
```

---

## Resulting Structure

```text
python/src/services/
├── README.md
├── __init__.py
├── recorder/
│   ├── __init__.py
│   ├── recorder_service.py
│   ├── sources/
│   │   ├── __init__.py
│   │   └── polymarket_source.py
│   └── sinks/
│       ├── __init__.py
│       ├── local_sink.py
│       └── s3_sink.py
└── trader/
    ├── __init__.py
    ├── trade_executor.py
    └── trade_monitor.py
```

---

## Next Steps After Structure Fix

- Implement `polymarket_source.py` (read-only data ingestion)
- Write to `local_sink.py` (JSONL output)
- Add `s3_sink.py` for AWS storage
- Lock output schema for simulation compatibility

This structure keeps Phase 1 **safe, auditable, and scalable**.
