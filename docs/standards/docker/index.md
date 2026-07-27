# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live
under `infra/`, and there may be several; each image is built from its own
Dockerfile.

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts). The task
surface lives in `tasks/Taskfile.docker.yaml` — run `pls --list` to see it. There
is one `build`/`run`/`clean` group per Dockerfile (e.g. `docker:build:main` for
`infra/Dockerfile`), so the surface grows as Dockerfiles are added rather than
assuming a single image.

Each build task accepts an optional tag **suffix** after `--`; it is appended to
the `:local` tag (`pls docker:build:main -- 1` → `diene-workspace:local-1`). The
matching `run`/`clean` tasks take the same suffix so they act on the image you
built.

## CI/CD release structure

Publishing is driven by the `⚡reusable-docker.yaml` reusable workflow, called from `ci.yaml`
(every commit) and `cd.yaml` (release tag):

1. The reusable workflow sets up the builder with `AtomiCloud/actions.setup-docker` — a
   Namespace (nscloud) backed buildx builder with managed layer caching, so you do **not**
   manage the cache yourself.
2. It runs `./scripts/ci/docker.sh [version]`:
   - **CI** (no version) → pushes `<sha6>-<branch>`, `<branch>`, and `latest` (on the default
     branch).
   - **CD** (version = the git tag) → also pushes the semver tag. The buildx cache is warm, so
     this is effectively a re-tag rather than a rebuild.
3. Images are pushed to `${DOMAIN}/${GITHUB_REPO_REF}/<image_name>` (defaults to
   `ghcr.io/<owner>/<repo>/<image_name>`).

### Adding more images

Each image is one caller job — there is **no cap**. Add a job to both `ci.yaml`
and `cd.yaml`, pointing `dockerfile` at a real file owned by that descendant:

```yaml
jobs:
  api:
    uses: ./.github/workflows/⚡reusable-docker.yaml
    secrets: inherit
    with:
      image_name: api
      dockerfile: ./infra/<image>.Dockerfile
      version: ${{ github.ref_name }} # cd.yaml only
```

### Configuration (`⚡reusable-docker.yaml` inputs)

The authoritative input contract is the `on.workflow_call.inputs` block of
`.github/workflows/⚡reusable-docker.yaml`. Read it there: each input lists its
`required` flag, `type`, and `default`. This document does not copy the table,
so it cannot drift when an input is added or a default changes.

## Linting

There is no Dockerfile lint step.
