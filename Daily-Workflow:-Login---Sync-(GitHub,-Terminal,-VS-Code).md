# Daily Workflow: Login + Sync (GitHub, Terminal, VS Code)

This page describes the standard “start of day → work → end of day” routine for using **GitHub (SSH)**, **iTerm/Terminal**, and **VS Code** together.

---

## Quick Summary

- **Terminal (iTerm):** Sync code, run commands, commit/push  
- **VS Code:** Edit, search, debug, manage changes visually  
- **GitHub:** Pull requests, reviews, and source of truth  

---

# Start of Day Checklist

## 0) Open your tools
1. Open **iTerm2**
2. Open **VS Code**

---

## 1) Confirm GitHub SSH works (sanity check)

```bash
ssh -T git@github.com
```

Expected:

```
You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 2) Go to your workspace folder

```bash
cd ~/dev/polyproject
ls
cd Polymarket-Copy-Trading-Bot
```

---

## 3) Sync your local repo with GitHub

```bash
git checkout main
git pull
git fetch --all --prune
```

---

## 4) Switch to or create your working branch

```bash
git checkout Phase-1
git pull
git checkout -b feature/<short-description>
```

---

## 5) Open the repo in VS Code

```bash
code .
```

---

## 6) Confirm correct branch

```bash
git status
```

---

## 7) Run the project (example)

```bash
cd python
APP_MODE=recorder python -m src.main
```

---

# Work Loop

```bash
git status
git diff
python -m src.main
```

---

# End of Day Checklist

```bash
git add .
git commit -m "Phase 1: add heartbeat to system_health"
git push -u origin feature/<short-description>
```

---

# Open Pull Request

1. Go to GitHub repo  
2. Click **Compare & pull request**  
3. Add description  
4. Request review  
5. Merge when approved  

---

# Best Practices

- Never work directly on `main`
- One branch = one task
- Commit small and often
- Pull before starting work
- Push before stopping work
