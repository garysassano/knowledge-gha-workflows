# Quickstart

## Which Example Should I Start From?

| Requirement | Start with | Notes |
| --- | --- | --- |
| CDK diff/deploy after building Rust Lambda and Trunk UI artifacts | `examples/cdk/rust-cdk-cicd.yml` | Copy into `.github/workflows/` and align paths with your repo layout. |
| Terraform plan on PR and apply when the PR closes merged | `examples/terraform/workflows/tf_workflow_a.yml` | Simpler event model, but apply is tied to `pull_request.closed`. |
| Terraform plan on PR and apply on push to `main` | `examples/terraform/workflows/tf_workflow_b.yml` | Includes AWS OIDC and SSH setup for private modules. |
| Terraform manual choice between plan/apply | `examples/terraform/workflows/tf_workflow_c.yml` | Adds `workflow_dispatch.inputs.tf_action`. |
| Terraform scheduled apply support | `examples/terraform/workflows/tf_workflow_d.yml` | Includes scheduled-run expression support, but no `schedule` trigger is present in the imported file. |
| Docker build and push with cache comparison | `examples/terraform/workflows/docker_build_push.yml` | Shows both GitHub Actions cache and ECR registry cache patterns. |
| Delete old workflow runs | `examples/terraform/workflows/delete_workflows.yml` | Manual cleanup workflow using `Mattraks/delete-workflow-runs`. |
| Create repositories from YAML | `examples/terraform/provisioning/` | Terraform provider model for repo creation and `main` branch protection. |

## Copy Checklist

1. Move workflow examples into `.github/workflows/` in the target repo.
2. Replace placeholder names, paths, regions, role names, and environment names.
3. Check permissions against the actions used by the chosen workflow.
4. Decide whether apply is allowed from `push`, `pull_request.closed`, `workflow_dispatch`, or `schedule`.
5. Verify action and provider versions before using the example in production.

