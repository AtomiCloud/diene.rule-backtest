# Upstream Changes

This file is required by `REVIEW-RULES.md` Rule 1. It records the birth-trace
classification performed for this compliance pass and any defects found in
upstream-owned (`source: main`) content that were not fixed in place.

Classification method: `git log --follow --diff-filter=A --name-status` (add
event) per path, cross-checked with `git log --follow --name-status` (full
history, to catch renames) and, where the file has no in-file ownership
markers, `git diff <last-upstream-commit> <first-workspace-commit> -- <path>`
to see whether the specific region actually changed at the workspace boundary
or only passed through a rename/no-op.

The repository's own history has two lines: the upstream chain
(`24105ef` "materialize atomi/nix sample (yes_basic_yes_llm) as chain root"
through `c6046ac`) and this repo's own workspace spine, starting at `f74cf31`
"materialize workspace spine baseline" and merged with the upstream chain at
`fc6070f`. Content whose last real change is on the `24105ef..c6046ac` line is
`source: main`; content whose last real change is at `f74cf31` or later is
`source: workspace`.

## Audited files

All files changed in this compliance pass, plus every file under `docs/`
(Rule 1's mandatory doc-audit scope):

| File                                           | Classification            | Basis                                                                                                                                                                                                      |
| ---------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `nix/packages.nix`                             | workspace                 | edited region has explicit `# ### workspace` / `# #### source: workspace` markers                                                                                                                          |
| `nix/env.nix`                                  | workspace                 | edited regions (`dev`, `lint`, `main` groups) have explicit `# ### workspace-*` / `# #### source: workspace` markers                                                                                       |
| `nix/pre-commit.nix`                           | workspace                 | edited regions (`validator-runtime`/`validator`, `a-helm-lint`) confirmed via `git diff c6046ac f74cf31 -- nix/pre-commit.nix` to be added fresh at `f74cf31`, absent from the last upstream-line revision |
| `tasks/Taskfile.docker.yaml`                   | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `tasks/Taskfile.helm.yaml`                     | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/docker/index.md`               | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/helm/index.md`                 | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/taskfile/index.md`             | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/linting/index.md`              | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/ci-cd/index.md`                | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/conventional-commits/index.md` | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/semantic-release/index.md`     | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `docs/standards/shell-scripts/index.md`        | workspace                 | added (`A`) at `f74cf31`                                                                                                                                                                                   |
| `README.md`                                    | mixed, explicitly marked  | edited region (`## Commands`) falls inside the file's own `<!-- ### workspace --><!-- #### source: workspace -->` marked block                                                                             |
| `docs/standards/nix/index.md`                  | **upstream** (mixed file) | see defect record below — edit reverted                                                                                                                                                                    |
| `docs/developer/CommitConventions.md`          | workspace                 | added (`A`) at `f74cf31`; not edited (generated file, already points to itself correctly)                                                                                                                  |
| `docs/domain/README.md`                        | workspace                 | added (`A`) at `f74cf31`, further modified at `442d808`; not edited (reviewed, no Rule 2 violation)                                                                                                        |
| `docs/standards/infisical/index.md`            | workspace                 | added (`A`) at `f74cf31`; not edited (reviewed, no Rule 2 violation)                                                                                                                                       |
| `docs/standards/service-tree/index.md`         | workspace                 | added (`A`) at `f74cf31`; not edited (reviewed, process/naming convention content, not an inventory)                                                                                                       |

## Rule 1 defect records

### `docs/standards/nix/index.md`

- **What**: The file (originally `docs/developer/standard/nix.md`, renamed to
  its current path by the workspace-spine commit `f74cf31` with no content
  change — confirmed byte-identical via `diff` against the pre-rename
  upstream revision at `3b4188a`) ends with a dead link to a "Reference"
  document at `.claude/skills/nix/reference.md`. That path does not exist —
  only `.claude/skills/nix/SKILL.md` is present.
- **Why not fixed in place**: The content is upstream-owned — it was authored
  on the upstream chain (present already at `3b4188a`, before the workspace
  spine existed) and only relocated, not rewritten, by the workspace commit.
  Applying the upstream-adoption test: is there any reason the upstream
  source would refuse a fix that removes a dead link to a file that doesn't
  exist? No — this is a plain broken-reference cleanup with no
  template-specific rationale to keep it. It is recorded here rather than
  patched locally, and the local file is left as upstream shipped it.
- **Note**: An in-place edit removing this line was made during this pass and
  has since been reverted (`git checkout -- docs/standards/nix/index.md`) once
  the upstream/workspace boundary was confirmed via the rename+diff check
  above, so this record replaces that edit.

No other upstream-owned defects were found in the files audited this pass.
