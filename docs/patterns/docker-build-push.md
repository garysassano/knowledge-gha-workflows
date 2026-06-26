# Docker Build And Push

Copyable example: [`examples/terraform/workflows/docker_build_push.yml`](../../examples/terraform/workflows/docker_build_push.yml)

## What It Shows

| Area | Pattern |
| --- | --- |
| Reuse | Exposes a `workflow_call` workflow |
| Matrix | Builds multiple images across test, staging, and prod dimensions |
| AWS auth | Configures credentials, then logs in to Amazon ECR |
| Buildx | Uses `docker/setup-buildx-action` with a pinned BuildKit image |
| Cache option A | GitHub Actions cache with `type=gha` and per-image scope |
| Cache option B | ECR registry cache with `type=registry` and `mode=max` |

## Caveats

- The example includes both cache approaches as adjacent build steps. In a live workflow, usually keep one.
- Replace the image matrix, `docker/${{ matrix.image }}/` contexts, and `ECR_NAMESPACE`.
- Ensure `AWS_REGION` and ECR permissions are available to the caller.

