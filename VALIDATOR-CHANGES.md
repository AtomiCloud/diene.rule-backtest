# Validator changes needed

Per `REVIEW-RULES.md`, stripping ownership markers from single-owner files made
`scripts/validate/many-owner.sh` stale: it hard-codes a target list (`.gitignore`,
`.dockerignore`, `Taskfile.yaml`, `CLAUDE.md`, every `nix/*.nix`, every
`.github/workflows/*.yaml|yml`) and now demands a keyed block in files that
correctly have none. The rule forbids editing the validator to fix this, so this
is only a report of what it should expect instead.

**Validator:** `scripts/validate/many-owner.sh`

**Files to drop from its target list** (now single-owner, markers correctly
removed, validator will fail with "has no keyed block" until it's updated):

- `nix/fmt.nix`
- `.github/workflows/cd.yaml`
- `.github/workflows/release.yaml`
- `.github/workflows/⚡reusable-build.yaml`
- `.github/workflows/⚡reusable-docker.yaml`
- `.github/workflows/⚡reusable-helm.yaml`
- `.github/workflows/⚡reusable-precommit.yaml`
- `.github/workflows/⚡reusable-release.yaml`
- `.github/workflows/⚡reusable-test.yaml`
- `.github/workflows/🛡️merge-gatekeeper.yml`

**What it should expect instead:** the validator's `find nix -maxdepth 1 ...` and
`find .github/workflows -maxdepth 1 ...` globs should exclude the files above (or
the whole many-owner check should move to discovering targets by "file actually
contains a `#### source:` line" rather than a fixed file list), so it stops
demanding markers in files whose only owner is `workspace` or `bun-base`.

**Files that remain valid many-owner targets** (still carry blocks from 2+
distinct sources, unchanged): `.gitignore`, `.dockerignore`, `Taskfile.yaml`,
`CLAUDE.md`, `nix/env.nix`, `nix/packages.nix`, `nix/pre-commit.nix`,
`nix/shells.nix`, `.github/workflows/ci.yaml`.
