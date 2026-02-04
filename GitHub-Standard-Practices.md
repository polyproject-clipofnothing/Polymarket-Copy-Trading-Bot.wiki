# GitHub Standard Practices & Must‑Use Features

## Core GitHub Standards

### Repositories
- One repository per project
- Clear, descriptive repository names
- Private by default
- Archive unused repositories

### README.md (Mandatory)
Include:
- Project purpose
- Tech stack
- Local setup instructions
- Deployment steps
- Folder structure overview

Optional:
- Architecture diagrams
- Screenshots
- Roadmap

---

## Branching Strategy

### Branch Types
- `main` – production-ready code only
- `dev` – integration branch (optional)
- `feature/*` – new features
- `fix/*` or `hotfix/*` – bug fixes

Rules:
- Never commit directly to `main`
- One feature or fix per branch

---

## Commit Standards

### Commit Message Format
```
type: short description
```

Types:
- feat
- fix
- docs
- refactor
- chore

Examples:
- feat: add S3 backend for Terraform state
- fix: handle null response from API

---

## Pull Requests

Pull Requests are required for all changes.

PRs must include:
- What changed
- Why it changed
- How to test

Best practices:
- Keep PRs small
- One logical change per PR
- Link related issues

---

## Issues

Use GitHub Issues for:
- Bugs
- Features
- Documentation
- Technical debt

Recommended labels:
- bug
- enhancement
- documentation
- blocked

---

## Security & Secrets

Never commit:
- API keys
- AWS credentials
- `.env` files
- Private keys

Use:
- `.gitignore`
- GitHub Secrets

---

## GitHub Actions (CI/CD)

Minimum requirements:
- Run on pull requests
- Lint and format code
- Run tests
- Validate infrastructure code

---

## Repository Structure

```
.
├── README.md
├── .gitignore
├── .github/
│   └── workflows/
├── src/
├── tests/
├── docs/
└── scripts/
```

---

## Releases & Versioning

Use semantic versioning:
- v1.0.0
- v1.1.0
- v1.1.1

Create releases for:
- Production deployments
- Major features
- Breaking changes

---

## Collaboration & Access Control

- Limit admin access
- Enforce branch protection
- Require PR reviews
- Require passing CI checks

---

## Required GitHub Features

Mandatory:
- README.md
- Branching strategy
- Pull requests
- Issues
- `.gitignore`

Recommended:
- GitHub Actions
- Release tags
- Branch protection rules
- Code reviews
