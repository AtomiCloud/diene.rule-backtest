# Conventional Commits

This document describes the commit conventions used in the workspace template.

## Overview

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for structured commit messages.

## Format

```
type(scope): description
```

## Authoritative configuration

`atomi_release.yaml` owns commit types, scopes, descriptions, and release
effects. Read each entry under `types`; its `scopes` map contains the accepted
scopes and their `release` values. `specialScopes` contains behavior shared
across types. Do not copy those entries into documentation.

For a human-readable view, follow `conventionMarkdown.path` in
`atomi_release.yaml` to the generated conventions document. Do not assume the
output path or reproduce its contents here.

## Finding Your Commit Conventions

The releaser tool generates the document named by `conventionMarkdown.path`
from `atomi_release.yaml`. Read the generated headings and tables for the current
human-facing conventions, and read the YAML fields when automation needs the
machine-readable contract.

To view or regenerate the conventions after the releaser tool lands at C2 step
2p:

```bash
# Read conventionMarkdown.path, then view that file
yq '.conventionMarkdown.path' atomi_release.yaml

# Regenerate (if needed)
releaser conventions
```

Before step 2p, treat `atomi_release.yaml` as authoritative. The checked-in
generated document carries an explicit bootstrap notice, and the repository
does not claim that the `releaser` command is available yet.

## Release behavior

Release behavior is defined by the `release` value on the matching scope in
`atomi_release.yaml` and reflected in the generated conventions document. Read
that value rather than relying on a separately maintained type-to-release table.

## Breaking Changes

To indicate a breaking change, add `!` after the type/scope or add `BREAKING CHANGE:` footer:

```
feat!: remove deprecated behavior

or

feat: add replacement behavior

BREAKING CHANGE: This changes the API contract
```
