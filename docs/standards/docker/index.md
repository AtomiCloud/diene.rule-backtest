# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live under
`infra/`; there may be several.

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts). The authoritative
list of tasks — one `build:<key>`/`run:<key>`/`clean:<key>` set per Dockerfile — is in
`tasks/Taskfile.docker.yaml`; read it to see the current per-image tasks and their
`MAIN_IMAGE`-style tag variables.

Each build task takes an optional tag **suffix** after `--`; it is appended to the
image's `:local` tag:

```bash
pls docker:build:main            # -> diene-workspace:local
pls docker:build:main -- 1       # -> diene-workspace:local-1
pls docker:build:main -- hello   # -> diene-workspace:local-hello
```

The matching `run:<key>` and `clean:<key>` tasks take the same suffix so they act on the
image you built.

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

### Configuration

The authoritative list of inputs is the `inputs:` block of
`.github/workflows/⚡reusable-docker.yaml` — read it for each input's requiredness and
default; `image_name` and `dockerfile` are the two you set per job, the rest have
working defaults.

## Linting

There is no Dockerfile lint step.
