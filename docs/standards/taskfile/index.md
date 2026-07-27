---
id: taskfile
title: Taskfile Conventions
---

# Taskfile Conventions

`pls` is the repository task runner. Root tasks live in `Taskfile.yaml`; grouped
tasks live under `tasks/` and are included by namespace.

## Reading the task surface

The Taskfiles own the command list; this document does not copy it. Print the
current surface with `pls --list`, which reads the same files and shows each
task's `desc:`.

To read it at the source:

- `Taskfile.yaml` — every key under `tasks:` is a root command, and its `desc:`
  is the one-line purpose `pls --list` prints;
- `includes:` in that file maps each namespace to a grouped file under `tasks/`;
  a task defined in an included file is invoked as `pls <namespace>:<task>`, so
  the `includes:` block is the authoritative namespace list;
- `cmds:` is what the task runs, and `vars:` holds the repository-specific
  values (image and chart names) it substitutes.

A task defined but not listed by `pls --list` has no `desc:` — add one.

## Rules

1. Keep one- or two-line commands inline in Taskfiles.
2. Move conditional or multi-step local logic to `scripts/local/`.
3. Never call `scripts/ci/*` from a Taskfile; workflows own those entry points.
4. Use lowercase names and colon-separated namespaces.
5. Put repository-specific image and chart values in Taskfile `vars:` blocks.
6. Do not add progress-only `echo` commands; the runner already displays each
   command.

Each include and many-owner block remains self-contained so downstream strips
can remove only their own axis; the set of includes present is whatever
`Taskfile.yaml` currently declares.
