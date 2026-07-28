# Required validator changes

## `scripts/validate/many-owner.sh`

`REVIEW-RULES.md` requires ownership markers only in files with two or more
distinct template sources. The following files each have one source, so their
marker lines have correctly been removed:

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

The validator currently targets every top-level `nix/*.nix` file and every
workflow file, and therefore incorrectly requires keyed blocks and provenance
lines in these single-owner files. Update it to exclude these paths, or to
require markers only after it has established that a file has at least two
distinct sources. Until then, its red result for these files is expected and
compliant. This report records the required follow-up; the validator itself is
intentionally unchanged.
