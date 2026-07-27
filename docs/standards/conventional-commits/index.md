# Conventional Commits

This document describes the commit conventions used in the workspace template.

## Overview

We follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for structured commit messages.

## Format

```
type(scope): description
```

### Examples

```
type: add a capability
type(scope): update a scoped component
type(scope)!: make a breaking change
```

## Commit Types

Commit types and scopes are defined in `atomi_release.yaml`. That file owns the
vocabulary; this document does not restate it. Read the current types with:

```bash
yq '.types[].type' atomi_release.yaml
```

**Important**: Always refer to your project's generated `CommitConventions.md` for:

- Available types
- Available scopes for each type
- Release behavior (which types trigger releases)

## Finding Your Commit Conventions

Each project generates `CommitConventions.md` from its `atomi_release.yaml` configuration using the `releaser` tool. This file contains:

1. All available commit types
2. Available scopes for each type
3. Release behavior (major/minor/patch/no-release)
4. VAE examples for applicable types

To view or regenerate the conventions after `tools/releaser` lands at C2 step
2p:

```bash
# View the generated file
cat docs/developer/CommitConventions.md

# Regenerate (if needed)
releaser conventions
```

Before step 2p, treat `atomi_release.yaml` as authoritative. The checked-in
generated document carries an explicit bootstrap notice, and the repository
does not claim that the `releaser` command is available yet.

## Release Behavior

Different commit types trigger different release levels:

- **major**: Breaking changes
- **minor**: New features, non-breaking changes
- **patch**: Bug fixes
- **no-release**: Changes that don't trigger a release

Which level a given type produces is owned by `atomi_release.yaml` and reflected
in the generated `CommitConventions.md`. This document does not carry a copy of
that mapping.

### Reading a `types:` entry

Each entry under `types:` names one commit type and its `scopes:` map. A scope's
`release:` value selects its release level; `false` means the commit triggers no
release. To see every configured type with its scopes and levels:

```bash
yq '.types[] | {(.type): (.scopes | map_values(.release))}' atomi_release.yaml
```

`specialScopes:` defines scopes usable with any type. Read that mapping in
`atomi_release.yaml` for the scopes currently available.

## Breaking Changes

To indicate a breaking change, add `!` after the type/scope or add `BREAKING CHANGE:` footer:

```
type!: remove deprecated behavior

or

type: add replacement behavior

BREAKING CHANGE: This changes the API contract
```

## Summary

| Aspect            | Pattern                                      |
| ----------------- | -------------------------------------------- |
| **Format**        | `type(scope): description`                   |
| **Configuration** | `atomi_release.yaml`                         |
| **Reference**     | `docs/developer/CommitConventions.md`        |
| **Release**       | Type-specific (major/minor/patch/no-release) |
| **Breaking**      | Add `!` or `BREAKING CHANGE:` footer         |
