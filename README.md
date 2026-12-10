# Terraform Drift Remediation Bot

Scheduled GitHub Actions workflow running terraform plan across Azure subscriptions to detect manual drift and open labeled GitHub Issues.

## Architecture

```mermaid
graph LR
  Schedule[Nightly Cron] --> Plan[terraform plan -detailed-exitcode]
  Plan -->|Exit 0| Clean[No Drift]
  Plan -->|Exit 2| Parse[Parse Diff Summary]
  Parse --> Issue[Open GitHub Issue with Diff]
```

## Tech Stack

`Terraform, GitHub Actions, Azure OIDC, Python, GitHub API`

## Quick Start

1. Review `SPEC.md` for the full implementation blueprint.
2. Open this folder in **Antigravity** and prompt: *"Implement this repository following SPEC.md with production-grade tests and documentation."*
3. Push to GitHub and verify the `.github/workflows/ci.yml` pipeline passes.
