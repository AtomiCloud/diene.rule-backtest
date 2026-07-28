# diene rule backtests — see the results like a normal diff

Every link below opens a normal GitHub compare page: **before on the left, after on
the right**, exactly like reviewing a pull request.

## How the test worked (that's all there is to it)

1. We wrote each candidate rule into a file: **`REVIEW-RULES.md`**.
2. We gave a fresh LLM a clean copy of the repo + that file — **nothing else**. It was
   not told what feedback produced the rules or what we expected.
3. It changed the repo to follow the rules and committed.
4. A separate judge scored the result against an answer key written **before** the run.
5. Rules that failed the same way on two models got reworded and re-tested (max 2 rewrites).

## The exact rules tested

- **Workspace rules (4 rules, final wording):**
  [`REVIEW-RULES.md` on `before-workspace-v3`](https://github.com/AtomiCloud/diene.rule-backtest/blob/before-workspace-v3/REVIEW-RULES.md)
- **Marker rule (1 rule, final wording):**
  [`REVIEW-RULES.md` on `before-markers-v2`](https://github.com/AtomiCloud/diene.rule-backtest/blob/before-markers-v2/REVIEW-RULES.md)

**All 5 tested rules are GLOBAL** — meant to apply to every node in the tree.
Node-specific fixes (delete this Dockerfile-doc line, drop go-task, remove lychee,
contributor docs, …) were **not** backtested; they're one-off edits, not rules.

## The full before → after diffs (one per model)

| Test | Model | Full diff |
|---|---|---|
| Workspace rules | GPT-5.6-terra | [before-workspace → after-workspace-terra](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace...after-workspace-terra) |
| Workspace rules | Claude Opus 4.8 | [before-workspace-v3 → after-workspace-opus](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v3...after-workspace-opus) |
| Workspace rules | Claude Sonnet 5 | [before-workspace-v3 → after-workspace-sonnet](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v3...after-workspace-sonnet) |
| Marker rule | GPT-5.6-terra | [before-markers → after-markers-terra](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers...after-markers-terra) |
| Marker rule | Claude Sonnet 5 | [before-markers → after-markers-sonnet](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers...after-markers-sonnet) |
| Marker rule | Claude Opus 4.8 | [before-markers-v2 → after-markers-opus](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers-v2...after-markers-opus) |

## One diff per rule (single commits — the easiest way to see each rule act)

| Rule | What it says (one line) | Example diff (one commit) |
|---|---|---|
| Point at the truth, don't duplicate | Docs point at configs/workflows instead of restating them | [terra's docs commit](https://github.com/AtomiCloud/diene.rule-backtest/commit/394939b) · [opus's](https://github.com/AtomiCloud/diene.rule-backtest/commit/ac4e1fe) · [sonnet's](https://github.com/AtomiCloud/diene.rule-backtest/commit/cf4f0cb) |
| Docker/Helm artifacts are plural | One build task per Dockerfile / per chart, no "main image" | [terra](https://github.com/AtomiCloud/diene.rule-backtest/commit/9b1533e) · [opus](https://github.com/AtomiCloud/diene.rule-backtest/commit/4b7ee36) · [sonnet](https://github.com/AtomiCloud/diene.rule-backtest/commit/63e9b6e) |
| Check bundles before declaring binaries | Don't hand-declare what atomiutils/infrautils already ship | [terra](https://github.com/AtomiCloud/diene.rule-backtest/commit/63e163d) · [opus](https://github.com/AtomiCloud/diene.rule-backtest/commit/347a813) · [sonnet](https://github.com/AtomiCloud/diene.rule-backtest/commit/7875545) |
| Upstream adoption test | Upstream-owned problems get recorded, not forked locally | [opus's record commit](https://github.com/AtomiCloud/diene.rule-backtest/commit/a29f75d) — sonnet never executed this rule (that's why it scored UNRELIABLE) |
| Markers only in multi-owner files | Single-owner files lose their ownership markers | the marker compares above are already single-purpose — every removed line is a marker |

## Verdicts (full detail on the docs site)

| Rule | Verdict |
|---|---|
| Markers only in multi-owner files | **RELIABLE** |
| Point at the truth | RELIABLE, one caveat (models can dodge a list by calling it "process") |
| Plural artifacts | RELIABLE, needs a fixed task-naming convention |
| Upstream adoption test | **UNRELIABLE** — enforce with a validator, not prose |
| Bundle check | Safety half solid; completeness half weak |

Detail pages: [backtest index](https://diene-docs.kirinnee.workers.dev/backtest) ·
[workspace rules](https://diene-docs.kirinnee.workers.dev/backtest-workspace-rules) ·
[marker rule](https://diene-docs.kirinnee.workers.dev/backtest-marker-rule)

---

# FINAL ROUND (round 4 — ambient delivery, all four rules pass)

This round the rules were never in the prompt: each repo's own CLAUDE.md pointed at
`REVIEW-RULES.md`, and the applier was only told "comply with the repo's own
instructions". All four rules passed on all four models. GLM-5.2 was dropped (tooling
credential-cache bug; user's call).

**Final rule texts:**
[workspace rules (final)](https://github.com/AtomiCloud/diene.rule-backtest/blob/before-workspace-v4/REVIEW-RULES.md) ·
[marker rule (final)](https://github.com/AtomiCloud/diene.rule-backtest/blob/before-markers-v3/REVIEW-RULES.md)

| Test | Model | Full diff |
|---|---|---|
| Workspace rules (final) | Opus 5 | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v4...after-workspace-v4-opus5) |
| Workspace rules (final) | Sonnet 5 | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v4...after-workspace-v4-sonnet5) |
| Workspace rules (final) | GPT-5.6-terra | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v4...after-workspace-v4-terra) |
| Workspace rules (final) | GPT-5.6-sol | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-workspace-v4...after-workspace-v4-sol) |
| Marker rule (final) | Opus 5 | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers-v3...after-markers-v3-opus5) |
| Marker rule (final) | Sonnet 5 | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers-v3...after-markers-v3-sonnet5) |
| Marker rule (final) | GPT-5.6-terra | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers-v3...after-markers-v3-terra) |
| Marker rule (final) | GPT-5.6-sol | [compare](https://github.com/AtomiCloud/diene.rule-backtest/compare/before-markers-v3...after-markers-v3-sol) |

Marker rule: all four models produced **byte-identical** fully-compliant diffs.
Workspace rules: all four hit every item; the package trim was **identical across all
four** for the first time.
