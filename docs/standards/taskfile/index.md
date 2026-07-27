---
id: taskfile
title: Taskfile Conventions
---

# Taskfile Conventions

`pls` is the repository task runner. Root tasks live in `Taskfile.yaml`; grouped
tasks live under `tasks/` and are included by namespace.

## Current surface

The authoritative list of tasks is `Taskfile.yaml` and its includes under `tasks/`
(`tasks/Taskfile.docker.yaml`, `tasks/Taskfile.helm.yaml`, `tasks/Taskfile.secret.yaml`);
run `pls --list` to see every task currently registered.

## Rules

1. Keep one- or two-line commands inline in Taskfiles.
2. Move conditional or multi-step local logic to `scripts/local/`.
3. Never call `scripts/ci/*` from a Taskfile; workflows own those entry points.
4. Use lowercase names and colon-separated namespaces.
5. Put repository-specific image and chart values in Taskfile `vars:` blocks.
6. Do not add progress-only `echo` commands; the runner already displays each
   command.

The root file includes `docker`, `helm`, and `secret` task files. Each include
and many-owner block remains self-contained so downstream strips can remove only
their own axis.
