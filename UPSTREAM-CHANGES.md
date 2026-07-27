# Upstream changes

Rule references are to `REVIEW-RULES.md`.

## Rule 4 — blocked removal: `jq`, `yq-go`, `bash` in `nix/packages.nix`

- **File:** `nix/packages.nix` (`nix-2605` block, `source: workspace`), consumed by
  `nix/pre-commit.nix`'s `validator-runtime`.
- **What:** `jq`, `yq-go`, and `bash` are declared standalone even though the
  already-imported `atomiutils` bundle (from the `atomi` registry) ships binaries with
  the same names — verified via
  `ls "$(nix build --no-link --print-out-paths .#atomiutils)/bin"` and matching
  `--version` output against the standalone packages (`jq-1.8.1`, `yq v4.53.2`).
- **Why not removed:** `nix/pre-commit.nix`'s `validator-runtime` is a `pkgs.buildEnv`
  that merges `packages.bash`/`packages.jq`/`packages.yq-go` with `pkgs.coreutils`,
  `pkgs.findutils`, `pkgs.gnugrep`, and `pkgs.gnused` (deliberately GNU-flavored, not the
  bundle's own coreutils-alike tools). Repointing that buildEnv to source `jq`/`yq`/`bash`
  from `packages.atomiutils` instead was build-verified to break:
  ```
  pkgs.buildEnv error: two given paths contain a conflicting subpath:
    `.../findutils-4.10.0/bin/find' and `.../atomiutils/bin/find'
  ```
  (`atomiutils` ships its own `find`, colliding with the pinned `pkgs.findutils`.) This
  is a workspace-owned file, so the fix is not blocked by upstream ownership — it is
  blocked by a genuine, build-verified binary collision. A real fix would need either
  cherry-picking individual binaries out of `atomiutils` (e.g. via `pkgs.runCommand` +
  explicit `ln -s`, rebuilding `validator-runtime` as a curated symlink set instead of a
  wholesale `buildEnv` merge) or dropping `pkgs.findutils`/`pkgs.coreutils` from the merge
  in favor of `atomiutils`'s equivalents — both are more invasive than this pass's scope,
  so `jq`, `yq-go`, and `bash` remain declared in `nix/packages.nix` for this one
  consumer. They were already removed from every shell-facing group in `nix/env.nix`
  (`dev`, `lint`, `main`), so `default`/`ci`/`cd`/`releaser` shells now source `jq`/`yq`
  from `atomiutils` on `PATH`, not from the redundant declarations.
