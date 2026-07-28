# Shared probe authoring helpers

These files are chain-side only and are inherited from the workspace branch. Probe
definitions import them with relative paths; generated repositories never receive them.

`probes/lib/index.ts` owns the exported helper surface. Follow each export to its
implementation to read the current contract and emitted rows; the adjacent tests
show the supported behavior and mutation semantics. Structural mutation helpers
live in `probes/lib/mutations.ts`, which is authoritative for target selection.

Each branch's `probes/features.json` remains the class ledger. Validate it against
`probes/lib/features.schema.json`; stripped or dormant mechanisms have no entry.
