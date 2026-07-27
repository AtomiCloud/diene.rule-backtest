# Upstream changes

Changes that belong at the upstream source, not in this template.

Per [REVIEW-RULES.md](REVIEW-RULES.md) Rule 1, a problem found in vendored or
synced content is recorded here when the upstream source has no reason to refuse
the fix. Forking the local copy instead would create silent divergence. Each
entry states the **file**, **what** should change, and **why**.

Ownership in this repository is provenance-keyed: many-owner blocks marked
`#### source: main` (and `.claude/skills/vendor/`, which is sync-generated) are
upstream. Blocks marked `#### source: workspace` are local and are fixed in
place.

Remove an entry once the change has landed upstream and been re-pulled here.

## Open

### 1. `docs/standards/nix/index.md` — add a bundle-output pre-check to the package procedures

**File**: `docs/standards/nix/index.md` (upstream-owned; introduced by the
chain-root commit). Two sections: "Adding a Package" and "Adding a Binary to
PATH".

**What**: Both procedures go straight from "find the nix package" to "add it to
`nix/packages.nix`, then `nix/env.nix`". Neither tells the reader to first check
whether an already-imported bundle ships the binary. Add that step:

- In "Adding a Package", before adding to the registry group: list the outputs
  of the bundles the shell already imports and skip the manual declaration if
  the binary is there.

  ```bash
  ls "$(nix eval --raw .#<bundle>.outPath)/bin"
  ```

- In "Adding a Binary to PATH", as step 1 ahead of `nix search nixpkgs <name>`:
  if an imported bundle already provides the binary, it is already on PATH and
  nothing needs declaring.
- In the removal path, add that each removal is verified against the bundle's
  actual output, not against the bundle's name or its build inputs.

**Why**: REVIEW-RULES.md Rule 4 ("Check the bundles before declaring a binary —
one tool, one source") is enforced against every consumer of this document, but
the document teaches a procedure that omits the check, so following it produces
the violation. The correction is not template-specific: any repository using
these bundles benefits identically, so upstream has no reason to refuse it. The
fix must be made at the source and re-pulled rather than forked here.

**Note**: the duplicate binary declarations this repository currently carries
live in the `nix-2605` block of `nix/packages.nix`, which is
`#### source: workspace` — those are local fixes, not part of this entry.
