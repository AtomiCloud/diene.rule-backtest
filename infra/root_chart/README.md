# Helm chart

Helm charts live under `infra/`.

For this chart, [`Chart.yaml`](Chart.yaml) is authoritative for metadata,
[`values.yaml`](values.yaml) is authoritative for configurable defaults, and
[`templates/`](templates/) contains the rendered resource templates. Read those
sources directly rather than maintaining a second inventory here.

From the repository root, run `pls --list` and select the artifact-specific task
whose namespace matches this chart directory.
