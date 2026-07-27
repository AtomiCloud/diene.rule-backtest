# Helm

Helm conventions for Kubernetes chart packaging and deployment.

## Structure

Charts live under `infra/`, one directory each. The baseline ships a single
root chart, `infra/root_chart/`:

- `Chart.yaml` — chart metadata
- `values.yaml` — default values
- `templates/` — Kubernetes manifest templates

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts).
`tasks/Taskfile.helm.yaml` owns the task list — there is one
`deps`/`lint`/`template`/`debug` set per chart, keyed by the chart it targets,
so the commands are `pls helm:<chart>:lint` and so on. Run `pls --list` to see
the sets that currently exist, or read that file: each keyed block names its
`CHART` in `vars:`. The `template` and `debug` tasks forward extra
`helm template` arguments passed after `--`.

Chart linting is available directly and also runs in `pls lint`. Generated chart
docs are enforced by the `helm-docs` pre-commit hook.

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

The workflow owns its own inputs. They are declared under `on.workflow_call.inputs`
in `.github/workflows/⚡reusable-helm.yaml` — read them there rather than from a
copy here.

Each entry is one `with:` key you may pass from the caller job. `required: true`
means the caller must set it; otherwise `default:` is the value used when the
caller omits it, and an empty default (`''`) means the workflow treats the input
as unset. `type:` states what the value must be.

## Out of Scope

Per-landscape values files (e.g. `values.<landscape>.yaml`) are deferred and not part of
the generated scaffold.
