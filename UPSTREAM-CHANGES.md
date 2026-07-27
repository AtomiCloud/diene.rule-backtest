# Upstream changes

Findings in **upstream-owned** content (`source: main`, or files born at the
chain root before this repository's own spine). Per Review Rule 1 and the Rule 4
blocked-removal / hard-fallback clauses, these are recorded here rather than
forked into the local copy. Each entry names the file, the change, and why.

## Rule 4 — bundle-shipped binaries that cannot be removed locally

The workspace `nix-2605` group in `nix/packages.nix` (owned here) declared five
binaries that an already-imported bundle ships. Verified build-only by listing
the realised bundle output:

```bash
ls "$(nix build --no-link --print-out-paths .#atomiutils)/bin"   # ships bash, jq, yq
ls "$(nix build --no-link --print-out-paths .#infrautils)/bin"   # ships docker, helm
```

`atomiutils` and `infrautils` are imported into every shell through the
`system` env group (`nix/env.nix`, `source: main`).

- **docker-client** (ships `docker`, from `infrautils`) and **kubernetes-helm**
  (ships `helm`, from `infrautils`) were removed locally — every reference to
  them lived in `source: workspace` content, so the removal and the one
  dependent repoint (`a-helm-lint` → `${packages.infrautils}/bin/helm` in
  `nix/pre-commit.nix`) were applied in place. **Recorded here only for
  context; no upstream action required.**

- **bash**, **jq**, **yq-go** — BLOCKED, left in place. They are referenced
  directly by the `validator-runtime` `buildEnv` and the `validator` helper in
  the **unmarked preamble of `nix/pre-commit.nix`** (that file was added at the
  chain root — `git log --follow --diff-filter=A -- nix/pre-commit.nix` →
  `24105ef` — and the preamble carries no `source: workspace` marker, so it is
  upstream-owned). Removing the attributes would break those references, and the
  only repoint that keeps the build green edits upstream-owned code. Upstream
  should decide the fix.

  **Suggested upstream change** (in `nix/pre-commit.nix`): source these three
  tools for the validator runtime from the already-imported bundle
  (e.g. add `packages.atomiutils` to `validator-runtime.paths` and drop the
  individual `packages.bash` / `packages.jq` / `packages.yq-go` entries and the
  `${packages.bash}/bin/bash` uses in the `validator` helper), then the workspace
  can drop `bash`, `jq`, and `yq-go` from `nix-2605`. **Why:** one tool, one
  source (Rule 4); the bundle already provides all three.

## Rule 2 — broken pointer in an upstream-owned document

- **`docs/standards/nix/index.md`** (added at the chain root `24105ef` →
  upstream-owned). Its "See also" section points at
  `.claude/skills/nix/reference.md`, which does not exist in this repository
  (`.claude/skills/nix/` contains only `SKILL.md`). Rule 2 requires every
  pointer to resolve.

  **Suggested upstream change:** either ship `.claude/skills/nix/reference.md`
  in the nix skill, or drop the `Reference:` line from the "See also" list so the
  document only points at paths that exist.
