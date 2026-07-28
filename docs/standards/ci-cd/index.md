---
id: ci-cd
title: CI/CD Workflows
---

# CI/CD Workflows

GitHub Actions supplies triggers, permissions, runners, and inputs. Repository
logic stays in executable `scripts/ci/*.sh` files and runs through the matching
Nix shell.

## Workflow split

Three top-level workflows exist because each answers a different question: did
this push pass the gates (`CI`), should `main` cut a release (`Release`, chained
off a successful `CI` run rather than its own push trigger so it never races
CI), and does a published tag need artifacts (`CD`, its own tag-only trigger so
releases and commit-time checks never share a run). Read the exact `on:` blocks
in `.github/workflows/ci.yaml`, `release.yaml`, and `cd.yaml` — `a-workflow-names`
and `a-release-trigger` keep the names and trigger shape enforced.

Callers grant permissions, pass only repository-specific values, and use
`secrets: inherit`. Reusable workflows own setup and invoke exactly one existing
CI script.

## Reusable workflows

Each reusable workflow wraps exactly one `scripts/ci/*.sh` entrypoint run in a
matching Nix shell — that one-script-per-workflow wiring is what `a-workflow-wiring`
validates. Read `.github/workflows/⚡reusable-*.yaml` for the current mapping.

`AtomiCloud/actions.setup-nix@v3` checks out the repository, so do not add an
adjacent `actions/checkout`. Docker additionally uses
`AtomiCloud/actions.setup-docker@v2`.

## Pins and runners

Trusted actions (`AtomiCloud/`, `actions/`, `codecov/`, and `docker/`) use major
pins. Every other action uses an exact 40-character SHA plus its tag in a
trailing comment. Classification lives in `config/action-trust.json`.

Every nscloud Nix job carries exactly one shared tag:

```text
nscloud-cache-tag-atomi-nix-store-cache-linux-amd64
```

The organization stays constant; only runner OS and architecture vary. Never
introduce per-platform or per-service cache tags.

## Local reproduction

Use the same entry points as CI:

```bash
nix develop .#ci -c ./scripts/ci/pre-commit.sh
nix develop .#cd -c ./scripts/ci/docker.sh
nix develop .#cd -c ./scripts/ci/helm.sh
```

The Docker and Helm scripts build locally by default. Their reusable workflows
set the documented environment contract to enable publishing.

## Artifact publishing

Docker and Helm callers pass per-repository image or chart values through
workflow `with:` inputs. Empty release versions produce commit builds; CD passes
the tag as the version. Add another image or chart as another caller job rather
than putting repository-specific branching into the reusable workflow.

Release execution is wired now but awaits the C2 step-2p `tools/releaser` fold;
the workspace does not claim a working `releaser` binary before then.
