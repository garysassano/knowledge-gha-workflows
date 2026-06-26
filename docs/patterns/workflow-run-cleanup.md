# Workflow Run Cleanup

Copyable example: [`examples/terraform/workflows/delete_workflows.yml`](../../examples/terraform/workflows/delete_workflows.yml)

## What It Shows

| Area | Pattern |
| --- | --- |
| Trigger | Manual `workflow_dispatch` cleanup |
| Retention | Keep runs newer than a day count and preserve a minimum run count |
| Targeting | Optional workflow name/filename pattern |
| Filtering | Workflow state and run conclusion filters |
| Safety | `dry_run` input for simulated deletion |
| Permissions | `actions: write` and `contents: read` |

## Caveats

- Deleting workflow runs is destructive. Keep manual dispatch and dry-run support.
- The example uses `Mattraks/delete-workflow-runs@v2`; verify the action before production use.

