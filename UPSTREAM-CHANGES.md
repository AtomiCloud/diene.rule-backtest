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

### 2. `docs/standards/nix/index.md` — replace the live Nix topology snapshot with source navigation

**File**: `docs/standards/nix/index.md` (upstream-owned; it is a rename of the
chain-root Nix standard).

**What**: The Quick Reference, file-by-file wiring explanation, data-flow
diagram, and configuration-state assertions currently enumerate the repository's
Nix modules, imports, environment groups, shells, formatters, hooks, and
`.envrc` behavior. Replace those snapshots with a navigation procedure:

- read `flake.nix` for the current inputs, imports, and outputs;
- follow its imported `nix/*.nix` modules to see the current package, group,
  shell, formatting, and hook configuration; and
- read `.envrc` for the loaded shell and directory-local behavior.

Keep durable process guidance and clearly generic examples, but do not maintain
a second inventory or wiring diagram in the document.

**Why**: REVIEW-RULES.md Rule 2 requires documentation to point at the
artifact that owns extendable configuration rather than restating it. The Nix
topology can change independently whenever a module, group, shell, formatter,
or hook is added or removed. This correction benefits every consumer of the
upstream standard, so Rule 1 requires it to land upstream and be re-pulled
rather than forked here.
