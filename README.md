# Knowledge: IaC GitHub Actions Workflows

Agent-oriented reference notes and copyable examples for GitHub Actions workflows that build, validate, deploy, or maintain infrastructure-as-code systems.

## How To Navigate

Use `examples/` for short, copyable current examples. Use `raw/` when you need complete original source content or older Terraform workflow revisions.

| Need | Start with | What you will find |
| --- | --- | --- |
| CDK deploy pipeline with Rust Lambda/UI builds | [`examples/cdk/rust-cdk-cicd.yml`](examples/cdk/rust-cdk-cicd.yml) | RunsOn runners, Rust/Zig setup, `cargo lambda`, Trunk UI build, artifact download, CDK diff/deploy |
| Terraform plan/apply variants | [`examples/terraform/`](examples/terraform/) | PR plan, push-to-main apply, manual plan/apply, scheduled-apply expression support |
| Docker image build and push | [`examples/docker/build-push.yml`](examples/docker/build-push.yml) | Buildx, ECR login, `type=gha` cache, and registry cache examples |
| Delete old workflow runs | [`examples/maintenance/delete-workflows.yml`](examples/maintenance/delete-workflows.yml) | Manual cleanup with retention inputs, filters, and dry-run support |
| Provision GitHub repos with Terraform | [`examples/github-repos/`](examples/github-repos/) | YAML-driven `github_repository` and `github_branch_protection` resources |
| Compare with original source repos | [`raw/`](raw/) | Complete tracked imports from `gha-workflows-cdk` and `gha-workflows-tf` |

## IaC Example Selection

| Domain | Requirement | Prefer | Notes |
| --- | --- | --- | --- |
| CDK | Build Rust artifacts before CDK deploy | `examples/cdk/rust-cdk-cicd.yml` | Copy to `.github/workflows/` and align `paths`, repo directories, environments, and AWS role variables. |
| Terraform | Apply when a PR closes merged | `examples/terraform/pr-merge-apply.yml` | Minimal `devsectop/tf-via-pr` variant tied to `pull_request.closed`. |
| Terraform | Apply after merged code lands on `main` | `examples/terraform/push-main-apply.yml` | Adds AWS OIDC and SSH agent setup for private modules. |
| Terraform | Let operators manually choose plan or apply | `examples/terraform/manual-plan-apply.yml` | Adds `workflow_dispatch.inputs.tf_action`. |
| Terraform | Add scheduled apply behavior | `examples/terraform/scheduled-apply.yml` | Contains scheduled-run expressions, but the imported file does not define an `on.schedule` trigger. |
| Docker | Compare Docker cache approaches | `examples/docker/build-push.yml` | Shows both GHA cache and ECR registry cache; usually keep one in a live workflow. |
| Maintenance | Remove old workflow runs | `examples/maintenance/delete-workflows.yml` | Keep manual dispatch and dry-run support because deletion is destructive. |
| GitHub repos | Manage repositories as code | `examples/github-repos/` | Confirm GitHub provider version, token permissions, and branch-protection policy before applying. |

## Complete Raw Imports

| Path | Preserves |
| --- | --- |
| `raw/cdk/README.md` | Original `gha-workflows-cdk` README |
| `raw/cdk/cicd.yml` | Original `gha-workflows-cdk/.workflows/rust-cdk-cicd.yml` |
| `raw/terraform/README.md` | Original `gha-workflows-tf` README |
| `raw/terraform/workflows/` | Current original Terraform, Docker, and cleanup workflows |
| `raw/terraform/old/` | Older Terraform workflow revisions from `.github/workflows_old/` |
| `raw/terraform/repos/` | Original `repositories.yaml` and Terraform repository provisioning files |

## Copy Checklist

1. Copy only the example file or directory that matches the target workflow.
2. Replace placeholder names, paths, regions, role names, runner labels, and environment names.
3. Check `permissions:` against the actions and credentials used by the chosen workflow.
4. Decide which event is allowed to apply infrastructure: `push`, `pull_request.closed`, `workflow_dispatch`, or `schedule`.
5. Verify current action and Terraform provider versions before production use.

## Caveats

- The CDK workflow source came from `.workflows/`; live GitHub Actions workflows usually belong under `.github/workflows/`.
- The CDK workflow path filter references `.workflows/cdk-rust-deploy.yml`, while the curated example file is `examples/cdk/rust-cdk-cicd.yml`.
- The Terraform examples assume Terraform lives under `terraform/`.
- `push-main-apply.yml` through `scheduled-apply.yml` assume AWS OIDC and `secrets.PRIVATE_REPO_SSH_KEY`.
- Cloudflare appears as `TF_VAR_cloudflare_api_token` in some Terraform examples; remove or replace it when unrelated.
- `raw/` is for preservation. Prefer `examples/` when copying into another repo.

