# Agent Guide

This repository is a knowledge base for IaC-focused GitHub Actions workflow patterns.

Use the root `README.md` to choose a workflow, then inspect only the matching file under `examples/`. Read `raw/` only when complete provenance or historical behavior matters.

- Keep `README.md` as the single navigation surface and keep examples grouped by their existing domains.
- Preserve imports under `raw/` and their provenance. Curated examples may simplify them but must not silently change behavior.
- Verify current upstream documentation before updating action or provider versions, or claims about GitHub, AWS, or Terraform behavior.
- Document intentionally incomplete or environment-specific examples in `README.md`.
- Do not add credentials, organization-specific runner labels, account IDs, private repository details, or other unsanitized source data.
