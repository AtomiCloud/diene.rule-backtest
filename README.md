# Diene workspace baseline

<!-- ### nix-root -->
<!-- #### source: main -->

Diene's reproducible development environment is managed by Nix. Run `direnv allow` once, then use `pls` tasks from the loaded shell.

<!-- ### workspace -->
<!-- #### source: workspace -->

This branch is the workspace baseline inherited by downstream samples.

## Working in this repository

Run `pls --list` to read the current task surface generated from `Taskfile.yaml`
and its includes under `tasks/`. Each task description explains its purpose; the
task's `cmds` entry is authoritative for what it executes.

Repository instructions and the authoritative index of process standards live
in `CLAUDE.md`. Follow the linked standard before changing its surface.

Dockerfiles and Helm charts live under `infra/`. Their local tasks are named for
the individual artifact rather than assuming that the repository has only one.
