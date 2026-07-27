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
- Remove only the marker comment lines themselves. Never remove the content under
  them.
- Do not modify the validator or test code that implements the marker system — code
  that merely mentions the marker syntax is not a marker.

**Example.** A file whose only marker block says `#### source: alpha` has one owner:
delete its marker lines. A file with blocks from `alpha` and `beta` is genuinely
shared: keep everything.
