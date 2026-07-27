---
id: ci-cd
title: CI/CD Workflows
---

# CI/CD Workflows

GitHub Actions supplies triggers, permissions, runners, and inputs. Repository
logic stays in executable `scripts/ci/*.sh` files and runs through the matching
Nix shell.

## Reading the workflow topology

`.github/workflows/` owns the current pipeline — it is deliberately not copied
here. List the workflow files with `rg --files .github/workflows`, then read
each file at the point it owns:

- `on:` defines triggers and whether a workflow is callable;
- a caller's `jobs:` map defines the jobs that exist and each job's `uses:`
  target;
- a reusable workflow's `jobs:` map defines its setup and command; and
- the script named in that command owns the executable CI logic.

Callers grant permissions, pass repository-specific values, and use
`secrets: inherit`. Follow a caller job's `uses:` reference to understand the
reusable workflow it invokes rather than maintaining a second workflow list
here.

## Pins and runners

`config/action-trust.json` owns the action-trust classification, and each
workflow's `uses:` entries own its current pins. Consult both when adding or
updating an action rather than copying their contents into documentation.

Each job's `runs-on`, setup-action inputs, and cache configuration own its
runner and cache behavior. Preserve the shared-cache policy when changing a
job, but read the job configuration for the current tag and platform values.

## Local reproduction

To reproduce a job locally, follow its `uses:` target to the reusable workflow,
then run the command in that workflow's `run:` entry from the declared Nix
shell. The reusable workflow and its called script are authoritative for the
current shell, command, and environment contract.

## Artifact publishing

Reusable workflows declare their caller contract under
`on.workflow_call.inputs`; caller jobs supply the artifact-specific values under
`with:`. Read those files for the current input names and version behavior. Add
another image or chart as another caller job rather than putting
repository-specific branching into a reusable workflow.

Release execution is wired now but awaits the C2 step-2p `tools/releaser` fold;
the workspace does not claim a working `releaser` binary before then.
