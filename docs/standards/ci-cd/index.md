---
id: ci-cd
title: CI/CD Workflows
---

# CI/CD Workflows

GitHub Actions supplies triggers, permissions, runners, and inputs. Repository
logic stays in executable `scripts/ci/*.sh` files and runs through the matching
Nix shell.

## Authoritative workflow surface

Workflow definitions under `.github/workflows/` own the current triggers, jobs,
permissions, runners, and reusable-workflow inputs. Run
`rg --files .github/workflows` to enumerate them, then read each file's `on` and
`jobs` keys. For a reusable workflow, `on.workflow_call.inputs` is the input
contract.

Callers grant permissions, pass only repository-specific values, and use
`secrets: inherit`. Reusable workflows own setup and invoke exactly one existing
CI script. The workflow's `run` entry identifies both the Nix shell and the
script; the matching file under `scripts/ci/` owns the repository logic.

Each workflow's `steps[*].uses` entries own its current setup actions and pins.
Inspect those entries and the selected action's contract before adding a
separate checkout step; do not duplicate checkout when a setup action already
performs it.

## Pins and runners

`config/action-trust.json` owns the current trusted/non-trusted classification;
read its `actions` map instead of copying that inventory into documentation.
Trusted actions use major pins. Every other action uses an exact 40-character
SHA plus its tag in a trailing comment.

Every nscloud Nix job carries exactly one shared Nix-store cache tag. The
workflow `runs-on` values own its current spelling, while
`scripts/validate/cache-tags.sh` explains and enforces its required shape. Never
introduce per-service cache tags.

## Local reproduction

Use the same entry point as the workflow rather than maintaining a second
command inventory here: read its `run` value and execute that Nix-shell command
from the repository root. Artifact scripts build or validate locally by default;
their reusable workflows provide the environment that enables publishing.

## Artifact publishing

Docker and Helm callers pass per-repository image or chart values through
workflow `with:` inputs. Add another image or chart as another caller job rather
than putting repository-specific branching into the reusable workflow. The
caller values and artifact script own the current versioning behavior.

Release execution is wired now but awaits the C2 step-2p releaser-tool fold;
the workspace does not claim a working `releaser` binary before then.
