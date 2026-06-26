# Rust CDK CI/CD

Copyable example: [`examples/cdk/rust-cdk-cicd.yml`](../../examples/cdk/rust-cdk-cicd.yml)

## What It Shows

| Area | Pattern |
| --- | --- |
| Artifact build | Separate jobs build a Rust Lambda binary and a Trunk UI bundle |
| Cache | RunsOn Magic Cache plus `Swatinem/rust-cache` for Rust dependencies |
| Lambda build | `cargo lambda build` with Zig and `aarch64-unknown-linux-gnu` target |
| UI build | `trunk build --release` with `wasm32-unknown-unknown` target |
| CDK stages | `cdk-diff` runs before `cdk-deploy` |
| Environments | Matrix selects staging, production, or both based on event/input |
| AWS auth | `aws-actions/configure-aws-credentials` assumes a deploy role from environment variables |

## Caveats

- The imported source file lived under `.workflows/`; a consuming repo normally needs it under `.github/workflows/`.
- The imported `paths` filter references `.workflows/cdk-rust-deploy.yml`, while the copied file is named `rust-cdk-cicd.yml`. Align this before using it as a live workflow.
- The example assumes repo paths named `app/` and `cdk/`.
- The example assumes GitHub environments provide `AWS_REGION` and `AWS_DEPLOY_ROLE`.
- Runner labels are RunsOn-specific and should be replaced for standard GitHub-hosted runners.

