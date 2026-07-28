# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live
under `infra/`, and a repository may contain several.

## Local development

Local work uses the artifact-specific tasks in
`tasks/Taskfile.docker.yaml`; these tasks never call the CI scripts. Run
`pls --list` and select the `docker:` task whose artifact name matches the
Dockerfile. The task's `desc`, `vars`, and `cmds` fields are authoritative for
the current image name, arguments, and operation.

## CI/CD release structure

`.github/workflows/⚡reusable-docker.yaml` owns the reusable workflow contract.
Read `on.workflow_call.inputs` for caller inputs and the build step's `env` map
for the environment passed to `scripts/ci/docker.sh`. That script owns local
versus publishing behavior, image references, and tag calculation.

The reusable workflow uses a managed buildx builder and layer cache; callers do
not add their own cache implementation.

### Adding more images

Each Dockerfile gets its own caller job in every applicable caller workflow.
Use the reusable workflow's current input contract rather than copying its
fields or defaults into this document.
