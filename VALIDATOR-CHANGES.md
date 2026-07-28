# Validator changes needed after the marker strip

`REVIEW-RULES.md` ("Ownership markers only in multi-owner files") required stripping
ownership markers from every file whose blocks all came from a single template. The
marker-system code is exempt from edits, so this file records the validator change the
strip now requires instead of making it.

## Validator — `scripts/validate/many-owner.sh`

The script builds a fixed target list and then fails any target that has no keyed
block:

```sh
printf '%s\n' .gitignore .dockerignore Taskfile.yaml CLAUDE.md >"${tmp}"
find nix -maxdepth 1 -type f -name '*.nix' | sort >>"${tmp}"
find .github/workflows -maxdepth 1 -type f \( -name '*.yaml' -o -name '*.yml' \) | sort >>"${tmp}"
...
[ -z "${markers}" ] && echo "❌ many-owner target '${file}' has no keyed block" >&2 && exit 1
```

Both glob-based rules now sweep in single-owner files. Those files are correctly
marker-free under the new rule, so the validator's "no keyed block" failure is a stale
expectation, not a defect in the files.

### Files the validator still demands markers from, but must not

Compliant (markers stripped) and now caught by the `nix/*.nix` glob:

- `nix/fmt.nix` — was `workspace` only

Compliant (markers stripped) and now caught by the `.github/workflows/*` glob:

- `.github/workflows/cd.yaml` — was `workspace` only
- `.github/workflows/release.yaml` — was `workspace` only
- `.github/workflows/⚡reusable-build.yaml` — was `bun-base` only
- `.github/workflows/⚡reusable-docker.yaml` — was `workspace` only
- `.github/workflows/⚡reusable-helm.yaml` — was `workspace` only
- `.github/workflows/⚡reusable-precommit.yaml` — was `workspace` only
- `.github/workflows/⚡reusable-release.yaml` — was `workspace` only
- `.github/workflows/⚡reusable-test.yaml` — was `bun-base` only
- `.github/workflows/🛡️merge-gatekeeper.yml` — was `workspace` only

`nix/fmt.nix` is the first target in list order, so the run currently exits there and
never reaches the workflow files. All ten are listed because all ten would fail in turn.

### Files that must keep being checked (genuinely multi-owner)

- `.gitignore` — `bun-base`, `main`, `workspace`
- `.dockerignore` — `bun-base`, `workspace`
- `Taskfile.yaml` — `bun-base`, `workspace`
- `CLAUDE.md` — `bun-base`, `main`, `shared`, `workspace`
- `nix/env.nix` — `bun-base`, `main`, `workspace`
- `nix/packages.nix` — `bun-base`, `main`, `workspace`
- `nix/pre-commit.nix` — `bun-base`, `main`, `shared`, `workspace`
- `nix/shells.nix` — `main`, `workspace`
- `.github/workflows/ci.yaml` — `bun-base`, `workspace`

### What the validator should expect instead

Stop treating "is a `nix/*.nix` file" or "is a workflow file" as proof that a file is
many-owner. A marker-free file is now a legal state; only a file that _has_ markers
makes a claim the validator can check. Two options, either acceptable:

1. **Skip marker-free files.** Replace the hard failure with a `continue` when
   `markers` is empty, keeping the uniqueness and one-provenance-line-per-block checks
   for files that do carry markers. This keeps the globs and stays correct as templates
   add or drop ownership.
2. **Enumerate the many-owner targets.** Drop the two `find` rules and list exactly the
   nine files above. More precise today, but needs an edit whenever a file gains or
   loses a second owner.

Option 1 is recommended: it encodes the rule itself ("markers must be well-formed where
they exist; their absence is not an error") rather than a snapshot of today's ownership.

### Probe impact — `probes/many-owner-schema.ts`

Also exempt, and no change is needed under either option. Its mutation probe appends a
second `### workspace` / `#### source: workspace` block to `.gitignore`, which stays
many-owner and still trips the duplicate-key check. Under option 1 the baseline probe
goes green again once the validator skips marker-free files.

Until the validator is updated, red output from `scripts/validate/many-owner.sh` against
the files listed above is expected.
