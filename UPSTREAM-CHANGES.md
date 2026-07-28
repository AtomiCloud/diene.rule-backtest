# Upstream changes

## Audit scope and ownership

The mandatory birth trace (`git log --follow --diff-filter=A -- <path>`) was run
for every file under `docs/` and every file changed by this remediation. The chain
root (`24105ef`) is upstream; the workspace spine begins at `f74cf31`.

| File                                           | Classification                    | Basis                                                                                                                                  |
| ---------------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `docs/developer/CommitConventions.md`          | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/domain/README.md`                        | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/ci-cd/index.md`                | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/conventional-commits/index.md` | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/docker/index.md`               | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/helm/index.md`                 | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/infisical/index.md`            | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/linting/index.md`              | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/nix/index.md`                  | upstream                          | Born at upstream chain root `24105ef`; unmarked.                                                                                       |
| `docs/standards/semantic-release/index.md`     | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/service-tree/index.md`         | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/shell-scripts/index.md`        | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `docs/standards/taskfile/index.md`             | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `README.md`                                    | mixed; changed portion owned-here | Born upstream, but only its explicit `source: workspace` block changed.                                                                |
| `Taskfile.yaml`                                | owned-here                        | Explicit `source: workspace` block; born in workspace spine.                                                                           |
| `infra/root_chart/README.md`                   | owned-here                        | Born in workspace spine `f74cf31`.                                                                                                     |
| `infra/root_chart/README.md.gotmpl`            | owned-here                        | Created by this remediation.                                                                                                           |
| `nix/env.nix`                                  | owned-here                        | Born upstream, but only explicit `source: workspace` blocks changed.                                                                   |
| `nix/packages.nix`                             | owned-here                        | Born upstream, but only its explicit `source: workspace` block changed.                                                                |
| `nix/pre-commit.nix`                           | mixed                             | Born upstream; the changed validator prelude is unmarked and the Helm hook is in `source: workspace`. No `source: main` block changed. |
| `tasks/Taskfile.docker.yaml`                   | owned-here                        | Explicit `source: workspace` block; born in workspace spine.                                                                           |
| `tasks/Taskfile.helm.yaml`                     | owned-here                        | Explicit `source: workspace` block; born in workspace spine.                                                                           |
| `UPSTREAM-CHANGES.md`                          | owned-here                        | Created by this remediation.                                                                                                           |

The Rule 2 sweep also inspected the remaining README and skill documents. No
additional upstream-owned defects were found there.

## Upstream adoption requests

1. `docs/standards/nix/index.md` — remove or repair the pointer to
   `.claude/skills/nix/reference.md`. The file is not shipped by this repository,
   so the pointer does not resolve. Upstream should either drop the bullet or ship
   the reference file.

2. `docs/standards/nix/index.md` — replace its duplicated current `nix/` module
   inventory with a pointer to `nix/` and `flake.nix`'s wiring. The directory and
   configuration own that mutable inventory, so the prose will otherwise drift
   whenever a module is added or renamed.

3. `nix/pre-commit.nix` validator prelude — adopt the local Rule 4 repoint from
   the manually declared `bash`, `jq`, and `yq-go` packages to the imported
   `atomiutils` bundle. A realised-output build verified that `atomiutils/bin`
   exports `bash`, `jq`, and `yq`; retaining the manual declarations violates the
   one-binary/one-source rule. The prelude is upstream by birth trace, so upstream
   should adopt this change. Locally, the specific Rule 4 instruction requires the
   minimal repoint because this prelude is unmarked: its prohibition applies only
   to content in an explicit `source: main` block. No such block was changed.
