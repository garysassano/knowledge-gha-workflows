# AGENTS.md

This repository is a reference library of copyable GitHub Actions workflow patterns.

- Keep `README.md` as the single navigation table pointing to `examples/`.
- Every workflow file under `examples/` must pass `actionlint` and `biome check .` as enforced by `.github/workflows/ci.yml`.
- Keep top-level `permissions: { contents: read }` and scope write or `id-token: write` permissions to individual jobs; set `persist-credentials: false` on `actions/checkout`.
- Verify upstream action and provider releases before bumping versions; never leave broken paths, dead triggers, or duplicate steps in examples.
- Never commit credentials, account IDs, organization-specific runner labels, or private repository details.
- Write one sentence or paragraph per line in Markdown and never hard-wrap prose. Biome formats Markdown and YAML (`biome check --write .`).
