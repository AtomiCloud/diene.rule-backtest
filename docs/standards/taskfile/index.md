---
id: taskfile
title: Taskfile Conventions
---

# Taskfile Conventions

`pls` is the repository task runner. Root tasks live in `Taskfile.yaml`; grouped
tasks live under `tasks/` and may be included under a namespace or flattened into the
root keyspace.

## Task surface

`pls` reads [`Taskfile.yaml`](../../../Taskfile.yaml) and the includes under
[`tasks/`](../../../tasks). Run `pls --list-all` for the authoritative set of tasks;
each task's `desc:` documents what it does. The surface is owned by those files and
changes with them, so it is not restated here.

## Rules

1. Keep one- or two-line commands inline in Taskfiles.
2. Move conditional or multi-step local logic to `scripts/local/`.
3. Never call `scripts/ci/*` from a Taskfile; workflows own those entry points.
4. Use lowercase, colon-separated task keys.
5. Put an artifact's image or chart values in that artifact task's `vars:` block;
   never use a shared task or variable to stand in for multiple artifacts.
6. Do not add progress-only `echo` commands; the runner already displays each
   command.

The `includes:` block in [`Taskfile.yaml`](../../../Taskfile.yaml) is the source of
truth for which task files are composed and whether each is flattened. A flattened
include (`flatten: true`) contributes its tasks under the root keyspace, so each
build or chart task is keyed by its own artifact name — one task per Dockerfile
(`build:<name>`, e.g. `build:main`) and one per chart (`<chart directory>:<verb>`,
e.g. `root_chart:lint`) — rather than under an include namespace. Each include and
many-owner block remains self-contained so downstream strips can remove only their
own axis.
