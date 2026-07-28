---
id: ci-cd
title: CI/CD Workflows
---

# CI/CD Workflows

GitHub Actions supplies triggers, permissions, runners, and inputs. Repository
logic stays in executable `scripts/ci/*.sh` files and runs through the matching
Nix shell.

## Workflow structure

The workflow files in [`.github/workflows/`](../../../.github/workflows) own their
own triggers, permissions, runners, and inputs — read each file's `on:` block for
the authoritative trigger. The lanes are split by concern so each fails
independently: continuous integration, release calculation, and versioned delivery
run as separate workflows. Callers grant permissions, pass only repository-specific
values, and use `secrets: inherit`; reusable workflows own setup and invoke exactly
one existing CI script.

## Reusable workflows

The `⚡reusable-*.yaml` files in [`.github/workflows/`](../../../.github/workflows)
each set up their Nix shell and invoke exactly one `scripts/ci/*.sh` entry point.
Read the workflow file for the authoritative shell-and-script pairing; the
job-to-script wiring is enforced by a repository validator, so it is not restated
here.

Do not add redundant checkout steps next to reusable-workflow setup; inspect the
relevant workflow for its current setup actions and pins.

## Pins and runners

Trusted actions use major-version pins; every other action uses an exact
40-character SHA plus its tag in a trailing comment. Trust is classified per action
in [`config/action-trust.json`](../../../config/action-trust.json) — read that file
for the authoritative classification rather than inferring it from an owner prefix.

nscloud Nix jobs all share a single store-cache tag, defined in the reusable
workflows under [`.github/workflows/`](../../../.github/workflows); read them for the
exact tag. The organization stays constant and only runner OS and architecture vary —
never introduce per-platform or per-service cache tags.

## Local reproduction

Each reusable workflow's final `run:` line names its Nix shell and CI-script entry
point. Copy that line from [`.github/workflows/`](../../../.github/workflows) to
reproduce its lane locally; `scripts/validate/workflows.sh wiring` verifies that the
referenced script exists and is executable. The Docker and Helm scripts build locally
by default, while their reusable workflows provide the environment required for
publishing.

## Artifact publishing

Docker and Helm callers pass only artifact-specific values; reusable workflows own
the portable publish logic. Add another artifact as another caller job rather than
putting artifact-specific branching into the reusable workflow.

Release execution is wired now but awaits the C2 step-2p `tools/releaser` fold;
the workspace does not claim a working `releaser` binary before then.
