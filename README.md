# Knowledge: GitHub Actions Workflows

Agent-oriented reference notes and copyable examples for GitHub Actions workflow patterns across CDK, Terraform, Docker, repository provisioning, and workflow-run cleanup.

## Current Answer

Use this repository as a compact reference when designing or reviewing workflow automation. Start with [Quickstart](docs/quickstart.md), then open only the pattern page and example files that match the task.

The source material came from two smaller local repositories:

| Source repo | Imported scope |
| --- | --- |
| `sources/gha-workflows-cdk/` | Complete tracked content from `gha-workflows-cdk` |
| `sources/gha-workflows-tf/` | Complete tracked content from `gha-workflows-tf`, including old workflow versions |

## Choose A Path

| If you need to... | Start with |
| --- | --- |
| Pick the right example quickly | [Quickstart](docs/quickstart.md) |
| Build Rust artifacts before CDK deploy | [Rust CDK CI/CD](docs/patterns/rust-cdk-cicd.md) |
| Plan Terraform on PRs and apply later | [Terraform PR/Apply Workflows](docs/patterns/terraform-pr-apply.md) |
| Build and push Docker images with cache | [Docker Build And Push](docs/patterns/docker-build-push.md) |
| Delete old workflow runs manually | [Workflow Run Cleanup](docs/patterns/workflow-run-cleanup.md) |
| Provision GitHub repositories with Terraform | [GitHub Repository Provisioning](docs/patterns/github-repo-provisioning.md) |

## Documentation Map

| Section | Owns |
| --- | --- |
| [Docs](docs/README.md) | Routing, pattern summaries, and caveats |
| [Examples](examples/README.md) | Copyable workflow and Terraform files |
| `sources/` | Raw tracked files imported from the original repositories |
| [AGENTS.md](AGENTS.md) | Agent routing rules and maintenance constraints |
