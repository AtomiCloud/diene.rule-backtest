# Validator changes needed after marker strip

Stripping ownership markers from single-owner files (per `REVIEW-RULES.md`) made
one validator's target list stale. The marker-system code is exempt from edits,
so this report records the change instead of applying it.

## Validator: `scripts/validate/many-owner.sh`

**Problem.** The validator builds its target list by globbing (lines 7–9):

- explicit: `.gitignore`, `.dockerignore`, `Taskfile.yaml`, `CLAUDE.md`
- every `nix/*.nix` (maxdepth 1)
- every `.github/workflows/*.yaml` and `*.yml`

It then requires **every** target to contain at least one keyed `### <key>` /
`#### source:` block. After the strip, the files below are single-owner and now
carry no markers, so the validator fails them with
`❌ many-owner target '<file>' has no keyed block`. This red output is expected and
correct — these files rightly have no markers now.

**Files that should no longer be expected to carry keyed blocks** (drop from the
effective target set):

- `nix/fmt.nix` (was single-owner: `workspace`)
- `.github/workflows/cd.yaml` (`workspace`)
- `.github/workflows/release.yaml` (`workspace`)
- `.github/workflows/⚡reusable-build.yaml` (`bun-base`)
- `.github/workflows/⚡reusable-docker.yaml` (`workspace`)
- `.github/workflows/⚡reusable-helm.yaml` (`workspace`)
- `.github/workflows/⚡reusable-precommit.yaml` (`workspace`)
- `.github/workflows/⚡reusable-release.yaml` (`workspace`)
- `.github/workflows/⚡reusable-test.yaml` (`bun-base`)
- `.github/workflows/🛡️merge-gatekeeper.yml` (`workspace`)

**Targets that must remain checked** (genuinely multi-owner, still carry markers):

- `.gitignore`, `.dockerignore`, `Taskfile.yaml`, `CLAUDE.md`
- `nix/env.nix`, `nix/packages.nix`, `nix/pre-commit.nix`, `nix/shells.nix`
- `.github/workflows/ci.yaml`

**What it should expect instead.** The validator should only enforce keyed-block
shape on files that are *actually* multi-owner, rather than every file matched by
the `nix/*.nix` and `.github/workflows/*` globs. Suggested fix: restrict the target
list to files that contain at least one `#### source:` line (i.e. skip files with no
markers instead of failing them), while keeping the uniqueness and
one-provenance-per-block checks for the files that do have markers. The four
explicit multi-owner files can stay explicit.

## Downstream note (no action required here)

`probes/many-owner-schema.ts` (also exempt marker-system code) runs
`baseline-many-owner-schema-green`, which asserts the validator exits green. That
baseline will be red until the validator target list above is corrected. Its
`mutation-many-owner-schema-caught` probe still works: it appends a duplicate
`### workspace` block to `.gitignore` (a kept multi-owner file) and expects red.
