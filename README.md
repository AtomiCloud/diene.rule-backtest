# Diene workspace baseline

<!-- ### nix-root -->
<!-- #### source: main -->

Diene's reproducible development environment is managed by Nix. Run `direnv allow` once, then use `pls` tasks from the loaded shell.

<!-- ### workspace -->
<!-- #### source: workspace -->

This branch is the all-features workspace baseline inherited by every downstream sample. It does not list what is enabled here: the standards below, together with the configuration they point at, own the current capability surface — read them for what this workspace actually ships.

## Commands

`pls` is the task runner. The authoritative command surface is the Taskfiles
themselves — `Taskfile.yaml` for root tasks and `tasks/Taskfile.*.yaml` for the
namespaced groups it includes.

Run `pls --list` to print every task with its `desc:` line, or read the
Taskfiles directly: each key under `tasks:` is a command name, `desc:` states
what it does, and any namespace prefix comes from the `includes:` entry that
pulled that file in.

See [Taskfile conventions](docs/standards/taskfile/index.md) for the rules that
govern what may live in a task.

## Standards

- [CI/CD workflows](docs/standards/ci-cd/index.md)
- [conventional commits](docs/standards/conventional-commits/index.md)
- [Docker build and publishing](docs/standards/docker/index.md)
- [Helm charts and publishing](docs/standards/helm/index.md)
- [Infisical and secrets](docs/standards/infisical/index.md)
- [linting and pre-commit](docs/standards/linting/index.md)
- [Nix flakes and development shells](docs/standards/nix/index.md)
- [release automation](docs/standards/semantic-release/index.md)
- [service-tree identity](docs/standards/service-tree/index.md)
- [shell scripts](docs/standards/shell-scripts/index.md)
- [Taskfile conventions](docs/standards/taskfile/index.md)
