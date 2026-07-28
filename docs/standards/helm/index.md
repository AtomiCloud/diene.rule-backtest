# Helm

Helm conventions for Kubernetes chart packaging and deployment. Helm charts
live under `infra/`, and a repository may contain several.

## Local development

Local work uses the artifact-specific tasks in `tasks/Taskfile.helm.yaml`; these
tasks never call the CI scripts. Run `pls --list` and select the `helm:` task
whose namespace matches the chart directory. The task's `desc`, `vars`, and
`cmds` fields are authoritative for the current Helm command and arguments.

The current lint and documentation hooks are defined under `hooks` in
`nix/pre-commit.nix`. Read their `entry` and `files` fields instead of maintaining
a second hook inventory here.

## CI/CD release structure

`.github/workflows/⚡reusable-helm.yaml` owns the reusable workflow contract.
Read `on.workflow_call.inputs` for caller inputs and the build step's `env` map
for the environment passed to `scripts/ci/helm.sh`. That script owns validation,
version calculation, packaging, and publishing behavior.

### Adding more charts

Each chart gets its own caller job in every applicable caller workflow. Use the
reusable workflow's current input contract rather than copying its fields or
defaults into this document.

## Out of Scope

Per-landscape values files (e.g. `values.<landscape>.yaml`) are deferred and not part of
the generated scaffold.
