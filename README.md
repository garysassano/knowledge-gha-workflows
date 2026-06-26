# Knowledge: GitHub Actions Workflows

Agent-oriented reference notes and copyable examples for GitHub Actions workflow patterns across CDK, Terraform, Docker, repository provisioning, and workflow-run cleanup.

## How To Navigate

Use `examples/` for the short, copyable current examples. Use `raw/` when you need the complete original repo content or older Terraform workflow revisions.

| Need | Start with | What you will find |
| --- | --- | --- |
| CDK deploy pipeline with Rust Lambda/UI builds | [`examples/cdk.yml`](examples/cdk.yml) | RunsOn runners, Rust/Zig setup, `cargo lambda`, Trunk UI build, artifact download, CDK diff/deploy |
| Terraform plan/apply variants | [`examples/tf-a.yml`](examples/tf-a.yml) through [`examples/tf-d.yml`](examples/tf-d.yml) | PR plan, push-to-main apply, manual plan/apply, scheduled-apply expression support |
| Docker image build and push | [`examples/docker-build-push.yml`](examples/docker-build-push.yml) | Buildx, ECR login, `type=gha` cache, and registry cache examples |
| Delete old workflow runs | [`examples/delete-workflows.yml`](examples/delete-workflows.yml) | Manual cleanup with retention inputs, filters, and dry-run support |
| Provision GitHub repos with Terraform | [`examples/repos/`](examples/repos/) | YAML-driven `github_repository` and `github_branch_protection` resources |
| Compare with original source repos | [`raw/`](raw/) | Complete tracked imports from `gha-workflows-cdk` and `gha-workflows-tf` |

## Example Selection

| Requirement | Prefer | Notes |
| --- | --- | --- |
| Build Rust artifacts before CDK deploy | `examples/cdk.yml` | Copy to `.github/workflows/` and align `paths`, repo directories, environments, and AWS role variables. |
| Terraform apply when a PR closes merged | `examples/tf-a.yml` | Minimal `devsectop/tf-via-pr` variant tied to `pull_request.closed`. |
| Terraform apply after merged code lands on `main` | `examples/tf-b.yml` | Adds AWS OIDC and SSH agent setup for private modules. |
| Manual Terraform plan/apply choice | `examples/tf-c.yml` | Adds `workflow_dispatch.inputs.tf_action`. |
| Terraform scheduled apply behavior | `examples/tf-d.yml` | Contains scheduled-run expressions, but the imported file does not define an `on.schedule` trigger. |
| Compare Docker cache approaches | `examples/docker-build-push.yml` | Shows both GHA cache and ECR registry cache; usually keep one in a live workflow. |
| Remove old workflow runs | `examples/delete-workflows.yml` | Keep manual dispatch and dry-run support because deletion is destructive. |
| Manage GitHub repositories as code | `examples/repos/` | Confirm GitHub provider version, token permissions, and branch-protection policy before applying. |

## Complete Raw Imports

| Path | Preserves |
| --- | --- |
| `raw/cdk/README.md` | Original `gha-workflows-cdk` README |
| `raw/cdk/cicd.yml` | Original `gha-workflows-cdk/.workflows/rust-cdk-cicd.yml` |
| `raw/tf/README.md` | Original `gha-workflows-tf` README |
| `raw/tf/workflows/` | Current original Terraform, Docker, and cleanup workflows |
| `raw/tf/old/` | Older Terraform workflow revisions from `.github/workflows_old/` |
| `raw/tf/repos/` | Original `repositories.yaml` and Terraform repository provisioning files |

## Copy Checklist

1. Copy only the example file or directory that matches the target workflow.
2. Replace placeholder names, paths, regions, role names, runner labels, and environment names.
3. Check `permissions:` against the actions and credentials used by the chosen workflow.
4. Decide which event is allowed to apply infrastructure: `push`, `pull_request.closed`, `workflow_dispatch`, or `schedule`.
5. Verify current action and Terraform provider versions before production use.

## Caveats

- The CDK workflow source came from `.workflows/`; live GitHub Actions workflows usually belong under `.github/workflows/`.
- The CDK workflow path filter references `.workflows/cdk-rust-deploy.yml`, while the shortened example file is `examples/cdk.yml`.
- The Terraform examples assume Terraform lives under `terraform/`.
- `tf-b.yml` through `tf-d.yml` assume AWS OIDC and `secrets.PRIVATE_REPO_SSH_KEY`.
- Cloudflare appears as `TF_VAR_cloudflare_api_token` in some Terraform examples; remove or replace it when unrelated.
- `raw/` is for preservation. Prefer `examples/` when copying into another repo.

