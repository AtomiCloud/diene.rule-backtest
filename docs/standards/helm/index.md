# Helm

Helm conventions for Kubernetes chart packaging and deployment.

## Structure

The root chart lives in `infra/root_chart/`:

- `Chart.yaml` — chart metadata
- `values.yaml` — default values
- `templates/` — Kubernetes manifest templates

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts). The task
surface lives in `tasks/Taskfile.helm.yaml` — run `pls --list` to see it. There
is one `deps`/`lint`/`template`/`debug` group per chart (e.g.
`helm:lint:root_chart` for `infra/root_chart`), so the surface grows as charts
are added rather than assuming a single chart. `template`/`debug` accept extra
`helm template` args after `--`.

Chart linting also runs through `pls lint` (the pre-commit hooks). Generated
chart docs are enforced by the `helm-docs` pre-commit hook.

## CI/CD release structure

Publishing is driven by the `⚡reusable-helm.yaml` reusable workflow, called from `ci.yaml`
(every commit) and `cd.yaml` (release tag):

1. The reusable workflow uses `AtomiCloud/actions.setup-nix` and runs inside `nix develop .#cd`,
   so `helm`/`yq` come from the Nix store. The store is restored from the shared
   `nscloud-cache-tag-atomi-nix-store-cache-linux-amd64` (one cache for all Nix jobs — no per-service keys),
   which is why Helm needs Nix while Docker does not.
2. It runs `./scripts/ci/helm.sh <chart_path> [version]`:
   - **CI** (no version) → publishes `v0.0.0-<sha6>-<branch>`, with `appVersion` set to the
     commit version.
   - **CD** (version = the git tag) → publishes that release semver.
3. Charts are pushed (OCI) to `${DOMAIN}/${GITHUB_REPO_REF}` (defaults to
   `ghcr.io/<owner>/<repo>`).

In CI, Helm linting runs through the pre-commit hook (not a separate job).

### Adding more charts

Each chart is one caller job — there is **no cap**. Add a job to both `ci.yaml`
and `cd.yaml`, pointing `chart_path` at a chart that exists in that descendant:

```yaml
jobs:
  worker-chart:
    uses: ./.github/workflows/⚡reusable-helm.yaml
    secrets: inherit
    with:
      chart_path: ./infra/<chart>
      version: ${{ github.ref_name }} # cd.yaml only
```

### Configuration (`⚡reusable-helm.yaml` inputs)

The authoritative input contract is the `on.workflow_call.inputs` block of
`.github/workflows/⚡reusable-helm.yaml`. Read it there for each input's
`required` flag, `type`, and `default`. This document does not copy the table,
so it cannot drift when an input changes.

## Out of Scope

Per-landscape values files (e.g. `values.<landscape>.yaml`) are deferred and not part of
the generated scaffold.
