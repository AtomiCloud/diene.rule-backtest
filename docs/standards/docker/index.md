# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live under
[`infra/`](../../../infra) — there may be several, and each is built by its own task
and its own CI caller job rather than from a single fixed path.

## Local development

Local image builds run through the Docker tasks in
[`tasks/Taskfile.docker.yaml`](../../../tasks/Taskfile.docker.yaml); run
`pls --list-all` for the current set. There is one build task per Dockerfile, keyed
by the artifact name — a bare `infra/Dockerfile` is `pls build:main`, and
another Dockerfile uses `pls build:<basename without .Dockerfile>`. These tasks never
call the CI scripts.

## CI/CD release structure

The Docker caller and reusable workflow definitions in
[`.github/workflows/`](../../../.github/workflows), together with the matching
entry point in [`scripts/ci/`](../../../scripts/ci), own the current build setup,
tag policy, registry destination, and publish contract. Read those sources for the
current behavior.

### Adding more images

Each Dockerfile gets one caller job. Add an artifact-specific caller to the relevant
delivery workflows, while keeping reusable workflow logic free of
artifact-specific branching.

### Configuration

The reusable Docker workflow's inputs — their names, defaults, and which are
required — are defined in the `workflow_call:` block of its file in
[`.github/workflows/`](../../../.github/workflows) (`⚡reusable-docker.yaml`). Read
that block for the authoritative input contract.

## Linting

The configured Docker checks are defined in
[`nix/pre-commit.nix`](../../../nix/pre-commit.nix) and the workflow files; consult
those sources instead of a duplicated inventory here.
