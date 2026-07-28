# Helm

Helm conventions for Kubernetes chart packaging and deployment.

## Structure

Helm charts live under [`infra/`](../../../infra) — there may be several. Each chart
follows the standard Helm layout (`Chart.yaml` for metadata, `values.yaml` for
defaults, `templates/` for manifests) and is linted and published by its own task
and CI caller job rather than from a single fixed path.

## Local development

Local chart work runs through the chart tasks in
[`tasks/Taskfile.helm.yaml`](../../../tasks/Taskfile.helm.yaml); run `pls --list-all`
for the current set. Tasks are keyed `<chart directory>:<verb>` — e.g. `pls
root_chart:lint` and `pls root_chart:template` (extra `helm template` arguments pass
through after `--`). These tasks never call the CI scripts.

The task and local-gate surfaces are defined in
[`tasks/Taskfile.helm.yaml`](../../../tasks/Taskfile.helm.yaml) and
[`nix/pre-commit.nix`](../../../nix/pre-commit.nix); consult those sources rather
than a duplicated gate inventory here.

## CI/CD release structure

The Helm caller and reusable workflow definitions in
[`.github/workflows/`](../../../.github/workflows), together with the matching
entry point in [`scripts/ci/`](../../../scripts/ci), own the current Nix setup,
cache policy, versioning, registry destination, and publish contract. Read those
sources for the current behavior. Local chart gates, including generated-doc checks,
are defined in [`nix/pre-commit.nix`](../../../nix/pre-commit.nix).

### Adding more charts

Each chart gets one caller job. Add an artifact-specific caller to the relevant
delivery workflows, while keeping reusable workflow logic free of
artifact-specific branching.

### Configuration

The reusable Helm workflow's inputs — their names, defaults, and which are required —
are defined in the `workflow_call:` block of its file in
[`.github/workflows/`](../../../.github/workflows) (`⚡reusable-helm.yaml`). Read that
block for the authoritative input contract.

## Out of Scope

Per-landscape values files (e.g. `values.<landscape>.yaml`) are deferred and not part of
the generated scaffold.
