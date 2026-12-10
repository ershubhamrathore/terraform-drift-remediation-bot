# Specification: Terraform Drift Remediation Bot

## Objective
Scheduled GitHub Actions workflow running terraform plan across Azure subscriptions to detect manual drift and open labeled GitHub Issues.

## Target Tech Stack
Terraform, GitHub Actions, Azure OIDC, Python, GitHub API

## Directory Layout
- `.github/workflows/`
- `scripts/`
- `examples/`
- `docs/`

## Antigravity Implementation Prompt
> Build the `terraform-drift-remediation-bot` project according to this `SPEC.md`.
> Requirements:
> 1. Follow production DevSecOps best practices (no hardcoded secrets, pinned versions, input validation).
> 2. Include working unit/policy tests and a `Makefile` or `scripts/demo.sh`.
> 3. Keep `.github/workflows/ci.yml` passing on every PR.
