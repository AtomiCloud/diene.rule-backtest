# Shared probe authoring helpers

These files are chain-side only and are inherited from the workspace branch. Probe
definitions import them with relative paths; generated repositories never receive them.

The code owns what is available and what it means — this README does not repeat it.
Read it in this order:

- `index.ts` is the public barrel for the modules it exports.
- `helpers.ts` holds the direct-use execution expectations shared by individual
  probes.
- `definition.ts` owns the probe builders and the evidence classes they emit.
- `mutations.ts` owns the mutators and how they select their targets.
- `definition.test.ts` and `mutations.test.ts` pin the intended semantics; when a
  builder's or mutator's behaviour is in question, the test is the answer.

Each branch's `probes/features.json` remains the class ledger. Validate it against
`features.schema.json`; stripped or dormant mechanisms have no entry.
