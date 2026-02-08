# PR16: GitHub Actions OIDC role for Terraform (no SSO)

## Goal
Enable CI to run `terraform fmt` / `terraform validate` / `terraform plan` (and optionally `apply` on main) using **GitHub Actions OIDC**, with **least privilege** and **no long‑lived AWS keys**.

## High-level design
- GitHub Actions uses **OIDC** to assume an AWS IAM role.
- The role is scoped to:
  - Terraform remote state S3 bucket + DynamoDB lock table
  - Any resources Terraform manages (starting with your S3 artifacts bucket)
- CI runs from repo root but executes Terraform commands in `infra/terraform`.

---

## Step-by-step (high level)

### 1) Create a new branch
- Branch name example: `pr-16-ci-oidc-role`
- Base: `main` (or your integration branch if you use one)

### 2) Add GitHub OIDC provider (Terraform)
Create a Terraform file (example):
- `infra/terraform/iam_github_oidc.tf`

Include:
- `aws_iam_openid_connect_provider` for `token.actions.githubusercontent.com`
- Thumbprint(s) and audience `sts.amazonaws.com`

### 3) Create an IAM role trusted by GitHub OIDC (Terraform)
In the same file:
- `aws_iam_role.github_actions_terraform`

Trust policy should:
- Allow `sts:AssumeRoleWithWebIdentity`
- Restrict by:
  - `repo:<OWNER>/<REPO>:ref:refs/heads/*` (for plan)
  - Optionally: restrict apply to `ref:refs/heads/main`
- Optionally restrict to a single workflow by `sub` / `job_workflow_ref` patterns.

### 4) Attach least-privilege permissions (Terraform)
Create an inline policy or managed policy attached to the role:
- S3 tfstate bucket permissions (Get/List/Put/Delete for the `key`)
- DynamoDB lock table permissions (Get/Put/Update/Delete/Describe)
- If Terraform needs to create/update resources:
  - include only what your current stack uses (start with S3 + KMS if used)

### 5) Output useful values (Terraform)
Update `infra/terraform/outputs.tf` to output:
- role ARN (e.g., `github_actions_role_arn`)
- OIDC provider ARN (optional)

### 6) Apply Terraform locally (still via SSO)
Because CI role doesn't exist yet, you create it once using your current access:
- `aws sso login --profile polymarket-dev`
- `cd infra/terraform`
- `terraform init -backend-config=backend.hcl`
- `terraform plan`
- `terraform apply`

### 7) Add GitHub Actions workflow
Create:
- `.github/workflows/terraform.yml`

Workflow steps:
- checkout
- setup terraform
- configure AWS credentials using `aws-actions/configure-aws-credentials` (OIDC)
- run:
  - `terraform fmt -check`
  - `terraform init -backend-config=backend.hcl.example` **(CI-safe approach)** or use environment variables
  - `terraform validate`
  - `terraform plan`

Optional:
- apply only on push to main with manual approval.

### 8) Add repo documentation
Add:
- `docs/aws/10-github-actions-oidc.md`
Include:
- where to paste role ARN in workflow
- how to test a PR triggers a plan
- how apply is gated (if enabled)

### 9) Validation checklist
- Open a PR and confirm workflow runs
- Confirm it assumes role successfully (no static keys)
- Confirm plan runs and posts output (if you choose)

---

## PR Description (paste into GitHub)

### Summary
- Adds GitHub OIDC provider + IAM role for CI
- Adds least-privilege permissions for Terraform remote state
- Adds GitHub Actions workflow to run fmt/validate/plan on PRs

### Checklist
- [ ] OIDC provider created and scoped to `sts.amazonaws.com`
- [ ] GitHub Actions role trust policy restricts repo and refs
- [ ] Role has least-privilege policy for S3 tfstate + DynamoDB lock table
- [ ] Workflow uses OIDC (no long-lived keys)
- [ ] `terraform fmt -check`, `validate`, `plan` run successfully in CI
