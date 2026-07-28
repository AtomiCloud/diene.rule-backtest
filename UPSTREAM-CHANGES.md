# Upstream changes

- `docs/developer/CommitConventions.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/domain/README.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/ci-cd/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/conventional-commits/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/docker/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/helm/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/infisical/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/linting/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/nix/index.md` — upstream-owned; added at the chain root (`24105ef`).
- `docs/standards/semantic-release/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/service-tree/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/shell-scripts/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `docs/standards/taskfile/index.md` — owned here; added by the workspace spine (`f74cf31`).
- `README.md` — mixed ownership; the changed block is marked `source: workspace`, while the untouched opening block is marked `source: main`.
- `infra/root_chart/README.md` — owned here; added by the workspace spine (`f74cf31`).
- `infra/root_chart/README.md.gotmpl` — owned here; added by this compliance pass.
- `nix/env.nix` — mixed ownership; all changed lists are marked `source: workspace`.
- `nix/packages.nix` — mixed ownership; the changed package declarations are marked `source: workspace`.
- `nix/pre-commit.nix` — mixed ownership; the changed validator runtime was added by the workspace spine, and the changed Helm hook is marked `source: workspace`.
- `probes/hook-helm-docs.ts` — owned here; added by the workspace spine (`f74cf31`).
- `probes/lib/README.md` — owned here; added on the repository line after the workspace spine (`f20d53f`).
- `tasks/Taskfile.docker.yaml` — owned here; marked `source: workspace` and added by the workspace spine (`f74cf31`).
- `tasks/Taskfile.helm.yaml` — owned here; marked `source: workspace` and added by the workspace spine (`f74cf31`).
- `UPSTREAM-CHANGES.md` — owned here; required and added by this compliance pass.

## Upstream-owned defects

### `docs/standards/nix/index.md`

- Replace the derived Nix file/module topology in “Quick Reference”, “File
  Structure”, “Data Flow”, and “Key Concepts” with pointers to `flake.nix` and
  `nix/`, plus commands such as `rg --files nix` and `nix flake show` that expose
  the current truth. The duplicated topology must otherwise be updated whenever
  the configuration changes, contrary to Review Rule 2.
- Remove or repair the pointer to `.claude/skills/nix/reference.md`; that path
  does not exist. `.claude/skills/nix/SKILL.md` is the only tracked resource in
  that skill directory, so the current pointer violates Review Rule 2's
  requirement that pointers resolve.

No other upstream-owned defects were found.
