# Docker

Docker conventions for containerized builds and deployments. Dockerfiles live
under `infra/`, and each image is built from its own Dockerfile.

## Local development

Local work uses Taskfile one-liners (these never call the CI scripts).
`tasks/Taskfile.docker.yaml` owns the task list — there is one `build`/`run`/`clean`
set per image, keyed by the image it targets, so the commands are
`pls docker:<image>:build`, `:run`, and `:clean`. Run `pls --list` to see the
sets that currently exist, or read that file: each keyed block names its
`IMAGE` in `vars:`, and its `build` task also names the corresponding
`DOCKERFILE`.

Pass an optional tag **suffix** after `--`; it is appended to the `:local` tag:

```bash
pls docker:<image>:build            # -> <image>:local
pls docker:<image>:build -- 1       # -> <image>:local-1
pls docker:<image>:build -- hello   # -> <image>:local-hello
```

`run` and `clean` take the same suffix so they act on the image you built.

## CI/CD release structure

The caller workflows, `.github/workflows/⚡reusable-docker.yaml`, and
`scripts/ci/docker.sh` own the current build, cache, tag, and publishing
behavior. Trace a caller job's `uses:` reference to the reusable workflow, then
follow its command into the script; those artifacts are authoritative for the
values that apply now.

### Adding more images

Each image is one caller job — there is **no cap**. Add it to every caller
workflow in which that image should be built or published, pass its Dockerfile
and image values through the reusable workflow's declared inputs, and keep
repository-specific branching out of the reusable workflow.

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
