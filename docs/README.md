# Docs

This section turns the imported workflow snippets into a navigable reference. Use [Quickstart](quickstart.md) for selection, then open the relevant pattern page.

The `sources/` directory preserves every tracked file from the two original repositories. The `examples/` directory contains the cleaner copyable subset that the pattern pages route to.

| Pattern | Use when |
| --- | --- |
| [Rust CDK CI/CD](patterns/rust-cdk-cicd.md) | A CDK deploy needs build artifacts from Rust Lambda and UI jobs |
| [Terraform PR/Apply Workflows](patterns/terraform-pr-apply.md) | Terraform should plan on review events and apply from merge, push, manual, or scheduled events |
| [Docker Build And Push](patterns/docker-build-push.md) | Docker images need Buildx, ECR login, and cache examples |
| [Workflow Run Cleanup](patterns/workflow-run-cleanup.md) | Operators need a manual run-retention workflow |
| [GitHub Repository Provisioning](patterns/github-repo-provisioning.md) | Terraform should create repositories and branch protection from YAML input |

## Raw Imports

| Path | Contains |
| --- | --- |
| `../sources/gha-workflows-cdk/` | Original CDK repo README and workflow file |
| `../sources/gha-workflows-tf/` | Original Terraform repo README, current workflows, old workflow versions, YAML repository config, and Terraform files |
