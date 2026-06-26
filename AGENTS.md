# Agent Guide

This repository is a knowledge base for GitHub Actions workflow patterns. Optimize edits for retrieval by agents: keep the first-read pages short, preserve copyable examples, and record caveats near the relevant pattern page.

## Routing

Use this table before reading the whole repository.

| Task | Read first | Then inspect |
| --- | --- | --- |
| Find the best starting workflow | `docs/quickstart.md` | Matching file under `examples/` |
| CDK deploy pipeline with Rust Lambda or UI artifacts | `docs/patterns/rust-cdk-cicd.md` | `examples/cdk/rust-cdk-cicd.yml` |
| Terraform plan/apply behavior | `docs/patterns/terraform-pr-apply.md` | `examples/terraform/workflows/tf_workflow_*.yml` |
| Docker build/push cache behavior | `docs/patterns/docker-build-push.md` | `examples/terraform/workflows/docker_build_push.yml` |
| Old workflow-run cleanup | `docs/patterns/workflow-run-cleanup.md` | `examples/terraform/workflows/delete_workflows.yml` |
| GitHub repo provisioning | `docs/patterns/github-repo-provisioning.md` | `examples/terraform/provisioning/` |
| Verify complete original source content | `sources/` | `sources/gha-workflows-cdk/`, `sources/gha-workflows-tf/` |

## Editing Rules

- Keep examples copyable. If an example is intentionally incomplete or environment-specific, document that on the matching pattern page instead of hiding it.
- Do not add credentials, organization-specific runner labels, real account IDs, or private repository details.
- Prefer short tables that route to examples over long prose.
- When updating action versions, Terraform provider versions, or behavior that depends on upstream GitHub/AWS/Terraform state, verify current upstream documentation first.
- Preserve source provenance when moving or renaming examples.

## Known Source Imports

| Imported from | Stored here |
| --- | --- |
| Complete tracked contents of `gha-workflows-cdk` | `sources/gha-workflows-cdk/` |
| Complete tracked contents of `gha-workflows-tf` | `sources/gha-workflows-tf/` |
| `gha-workflows-cdk/.workflows/rust-cdk-cicd.yml` | `examples/cdk/rust-cdk-cicd.yml` |
| `gha-workflows-tf/.github/workflows/*.yml` | `examples/terraform/workflows/` |
| `gha-workflows-tf/repositories.yaml` and `terraform/*.tf` | `examples/terraform/provisioning/` |
