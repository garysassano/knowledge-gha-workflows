# Terraform PR/Apply Workflows

Copyable examples:

| File | Apply trigger | Extra behavior |
| --- | --- | --- |
| [`tf_workflow_a.yml`](../../examples/terraform/workflows/tf_workflow_a.yml) | `pull_request.closed` when merged | Minimal variant using `devsectop/tf-via-pr` |
| [`tf_workflow_b.yml`](../../examples/terraform/workflows/tf_workflow_b.yml) | `push` to `main` | Adds AWS OIDC and SSH agent for private modules |
| [`tf_workflow_c.yml`](../../examples/terraform/workflows/tf_workflow_c.yml) | `push` or manual `tf_action` | Manual plan/apply selection |
| [`tf_workflow_d.yml`](../../examples/terraform/workflows/tf_workflow_d.yml) | `push`, manual, or scheduled expression | Adds auto-approve for scheduled runs |

## Selection Notes

| Requirement | Prefer |
| --- | --- |
| Keep apply tied to PR merge event | `tf_workflow_a.yml` |
| Apply only after merged code lands on `main` | `tf_workflow_b.yml` |
| Let operators manually choose plan or apply | `tf_workflow_c.yml` |
| Add scheduled apply behavior | `tf_workflow_d.yml`, after adding an actual `schedule` trigger |

## Caveats

- All variants assume Terraform lives under `terraform/`.
- `tf_workflow_b.yml` through `tf_workflow_d.yml` assume AWS OIDC and `secrets.PRIVATE_REPO_SSH_KEY`.
- Cloudflare is represented through `TF_VAR_cloudflare_api_token`; remove or replace it when unrelated.
- `tf_workflow_d.yml` contains `schedule` handling in expressions, but the imported file does not define an `on.schedule` trigger.
- Verify the chosen `devsectop/tf-via-pr` and Terraform versions before production use.

