# Validator changes required

## `scripts/validate/many-owner.sh`

The validator currently treats every top-level Nix module and every GitHub Actions
workflow as a many-owner target. It should stop requiring keyed blocks and provenance
lines in these single-owner files:

- `nix/fmt.nix` (`workspace`)
- `.github/workflows/cd.yaml` (`workspace`)
- `.github/workflows/release.yaml` (`workspace`)
- `.github/workflows/⚡reusable-build.yaml` (`bun-base`)
- `.github/workflows/⚡reusable-docker.yaml` (`workspace`)
- `.github/workflows/⚡reusable-helm.yaml` (`workspace`)
- `.github/workflows/⚡reusable-precommit.yaml` (`workspace`)
- `.github/workflows/⚡reusable-release.yaml` (`workspace`)
- `.github/workflows/⚡reusable-test.yaml` (`bun-base`)
- `.github/workflows/🛡️merge-gatekeeper.yml` (`workspace`)

These files should instead be accepted with no ownership markers. The validator should
continue enforcing unique keyed blocks and one provenance line per block only for files
with contributions from two or more distinct sources.
