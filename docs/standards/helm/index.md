# Helm

Helm conventions for Kubernetes chart packaging and deployment.

## Structure

Charts live under `infra/`, one directory each. The chart set is owned by the
filesystem and task/workflow configuration, not this document: find it with
`rg --files -g 'Chart.yaml' infra`, then use each result's directory as that
chart's root. Within a chart, Helm's `Chart.yaml`, `values.yaml`, and
`templates/` provide its metadata, defaults, and manifests.

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts).
`tasks/Taskfile.helm.yaml` owns the task list — there is one
`deps`/`lint`/`template`/`debug` set per chart, keyed by the chart it targets,
so the commands are `pls helm:<chart>:lint` and so on. Run `pls --list` to see
the sets that currently exist, or read that file: each keyed block names its
`CHART` in `vars:`. The `template` and `debug` tasks forward extra
`helm template` arguments passed after `--`.

`nix/pre-commit.nix` owns the enabled chart linting and documentation hooks;
read it for the current gate set. `pls lint` runs the complete enabled hook set.

## CI/CD release structure

The caller workflows, `.github/workflows/⚡reusable-helm.yaml`, and
`scripts/ci/helm.sh` own the current publishing topology, setup, cache,
versioning, and registry behavior. Trace a caller job's `uses:` reference to
the reusable workflow, then follow its command into the script; those artifacts
are authoritative for the values that apply now.

### Adding more charts

Each chart is one caller job — there is **no cap**. Add it to every caller
workflow in which that chart should be built or published, pass the chart's
directory through the reusable workflow's declared input, and keep
repository-specific branching out of the reusable workflow.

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
