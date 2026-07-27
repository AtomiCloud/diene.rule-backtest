---
id: taskfile
title: Taskfile Conventions
---

# Taskfile Conventions

`pls` is the repository task runner. Root tasks live in `Taskfile.yaml`; grouped
tasks live under `tasks/` and are included by namespace.

## Current surface

Run `pls --list` for the current task surface — it is the generated view of what
exists. The definitions live in `Taskfile.yaml` (root tasks) and the namespaced
includes under `tasks/` (`Taskfile.docker.yaml`, `Taskfile.helm.yaml`,
`Taskfile.secret.yaml`); each `<namespace>:<task>` invocation maps to a task in
the matching include. This document does not re-list the tasks, because the
Taskfiles own that list.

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
