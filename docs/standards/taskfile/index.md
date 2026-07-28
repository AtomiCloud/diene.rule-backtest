---
id: taskfile
title: Taskfile Conventions
---

# Taskfile Conventions

`pls` is the repository task runner. Root tasks live in `Taskfile.yaml`; grouped
tasks live under `tasks/` and are included by namespace.

## Discovering the task surface

Run `pls --list` for the current command inventory. `Taskfile.yaml` owns root
tasks and the current include map; each included file under `tasks/` owns the
tasks in its namespace. Read a task's `desc` for its purpose, `vars` for
repository-specific values, and `cmds` for the command that actually runs.

## Rules

1. Keep one- or two-line commands inline in Taskfiles.
2. Move conditional or multi-step local logic to `scripts/local/`.
3. Never call `scripts/ci/*` from a Taskfile; workflows own those entry points.
4. Use lowercase names and colon-separated namespaces.
5. Put repository-specific image and chart values in Taskfile `vars:` blocks.
6. Do not add progress-only `echo` commands; the runner already displays each
   command.

Artifact task naming follows Rule 3 in `REVIEW-RULES.md`. Each include and
many-owner block remains self-contained so downstream strips can remove only its
own axis.
