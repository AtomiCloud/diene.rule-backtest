# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live
under `infra/`, and each image is built from its own Dockerfile.

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts).
`tasks/Taskfile.docker.yaml` owns the task list — there is one `build`/`run`/`clean`
set per image, keyed by the image it targets, so the commands are
`pls docker:<image>:build`, `:run`, and `:clean`. Run `pls --list` to see the
sets that currently exist, or read that file: each keyed block names its
`DOCKERFILE` and `IMAGE` in `vars:`.

Pass an optional tag **suffix** after `--`; it is appended to the `:local` tag:

```bash
pls docker:<image>:build            # -> <image>:local
pls docker:<image>:build -- 1       # -> <image>:local-1
pls docker:<image>:build -- hello   # -> <image>:local-hello
```

`run` and `clean` take the same suffix so they act on the image you built.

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

The workflow owns its own inputs. They are declared under `on.workflow_call.inputs`
in `.github/workflows/⚡reusable-docker.yaml` — read them there rather than from a
copy here.

Each entry is one `with:` key you may pass from the caller job. `required: true`
means the caller must set it; otherwise `default:` is the value used when the
caller omits it, and an empty default (`''`) means the workflow treats the input
as unset. `type:` states what the value must be.

## Linting

Whether a Dockerfile lint gate runs is owned by the hook set in
`nix/pre-commit.nix`, not by this document. See
[linting and pre-commit](../linting/index.md) for how to read that file and
`pre-commit run --all-files` for what currently runs.
