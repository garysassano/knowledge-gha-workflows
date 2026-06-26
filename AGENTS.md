# Agent Guide

This repository is a knowledge base for IaC-focused GitHub Actions workflow patterns. The root `README.md` is the primary navigation surface. Use `examples/` for short copyable files and `raw/` for complete preserved imports from the original repos.

## Routing

| Task | Read first | Then inspect |
| --- | --- | --- |
| Pick the right workflow | `README.md` | Matching file under `examples/` |
| CDK deploy with Rust Lambda or UI artifacts | `README.md#iac-example-selection` | `examples/cdk/rust-cdk-cicd.yml`, then `raw/cdk/cicd.yml` if provenance matters |
| Terraform plan/apply behavior | `README.md#iac-example-selection` | `examples/terraform/` |
| Docker build/push cache behavior | `README.md#iac-example-selection` | `examples/docker/build-push.yml` |
| Old workflow-run cleanup | `README.md#iac-example-selection` | `examples/maintenance/delete-workflows.yml` |
| GitHub repo provisioning | `README.md#iac-example-selection` | `examples/github-repos/` |
| Older Terraform workflow history | `README.md#complete-raw-imports` | `raw/terraform/old/` |
| Verify complete original source content | `README.md#complete-raw-imports` | `raw/cdk/`, `raw/terraform/` |

## Editing Rules

- Keep `README.md` as the single surfable knowledge page. Add short sections there instead of recreating nested docs unless the root file becomes too large to scan.
- Keep examples differentiated by domain: `examples/cdk/`, `examples/terraform/`, `examples/docker/`, `examples/maintenance/`, and `examples/github-repos/`.
- Preserve raw imports under `raw/`; if raw files are moved, keep their provenance clear in `README.md`.
- Do not add credentials, organization-specific runner labels, real account IDs, or private repository details.
- When updating action versions, Terraform provider versions, or behavior that depends on upstream GitHub/AWS/Terraform state, verify current upstream documentation first.
- If an example is intentionally incomplete or environment-specific, document the caveat in `README.md`.

## Source Provenance

| Original | Preserved path |
| --- | --- |
| `gha-workflows-cdk/README.md` | `raw/cdk/README.md` |
| `gha-workflows-cdk/.workflows/rust-cdk-cicd.yml` | `raw/cdk/cicd.yml` |
| `gha-workflows-tf/README.md` | `raw/terraform/README.md` |
| `gha-workflows-tf/.github/workflows/*.yml` | `raw/terraform/workflows/` |
| `gha-workflows-tf/.github/workflows_old/` | `raw/terraform/old/` |
| `gha-workflows-tf/repositories.yaml` and `terraform/*.tf` | `raw/terraform/repos/` |

