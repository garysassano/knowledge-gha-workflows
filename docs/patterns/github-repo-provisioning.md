# GitHub Repository Provisioning

Copyable examples: [`examples/terraform/provisioning/`](../../examples/terraform/provisioning/)

## What It Shows

| Area | Pattern |
| --- | --- |
| Input model | `repositories.yaml` maps repository names to options |
| Repository creation | `github_repository` creates each repository from YAML |
| Templates | Optional template repository support |
| Shared settings | Merge policy, auto-init, vulnerability alerts, branch deletion, and features |
| Protection | `github_branch_protection` applies `main` branch rules |
| Safety | `prevent_destroy` protects repositories and branch protection resources |

## Caveats

- The sample YAML has a schema-style commented block and two example repos.
- The Terraform uses `integrations/github` provider version `6.2.1` as imported.
- `ignore_changes = [description]` means descriptions can drift outside Terraform.
- The branch protection resource ignores required status check contexts.
- Confirm the provider version, token permissions, and organization policy before applying.

