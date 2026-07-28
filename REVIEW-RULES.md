# Review rules

This repository template has adopted the following rule. Audit the repository and
bring it into compliance.

## Rule — Ownership markers only in multi-owner files

This codebase uses block-ownership markers: a `### <block-key>` line followed by a
`#### source: <template>` line (written with the comment syntax of the host file).
They mark which template contributed a block to a file that several templates write
into, and a validator enforces their shape.

The rule: markers belong **only in files that more than one template actually
contributes to**. A file whose content comes from a single template carries **no
markers** — remove them. A file with blocks from two or more distinct sources keeps
its markers untouched.

- To decide, count the **distinct** `source:` values in the file: one distinct source
  → strip all marker lines from that file; two or more → leave the file alone.
- Remove only the marker comment lines themselves — plus, optionally, one blank
  line left directly adjacent by the removal when deleting it matches the file's
  formatting. Never remove the content under the markers.
- **Code exemption (per FILE, not per directory):** do not modify the code that
  implements the marker system — in this repository exactly
  `scripts/validate/many-owner.sh` and `probes/many-owner-schema.ts`. Code that
  merely mentions the marker syntax is not a marker. Every other file, wherever it
  lives (including other files under `scripts/validate/`), follows the normal
  strip/keep decision.
- **Validator staleness:** stripping markers may make a validator's target list
  stale — it may demand keyed blocks in files that now rightly have none. Do NOT
  edit the validator to fix this (the exemption above forbids it). Instead record
  the needed validator change in `VALIDATOR-CHANGES.md` at the repo root: which
  validator, which files, what it should expect instead. Leaving that report is the
  compliant end state; red validator output against the stripped files is expected
  and not yours to silence.

**Example.** A file whose only marker block says `#### source: alpha` has one owner:
delete its marker lines. A file with blocks from `alpha` and `beta` is genuinely
shared: keep everything.
