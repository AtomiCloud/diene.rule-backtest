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
feat: add a workspace capability
fix: resolve a release calculation defect
dep(patch): update a pinned dependency
ci: add workflow cache validation
```

## Commit Types

Commit types and scopes are defined in `atomi_release.yaml` (the `types:` list).
This document does not copy the vocabulary, because that file owns it and a probe
enforces it. Read the `types:` entries there, or the generated
`docs/developer/CommitConventions.md`, for the current set.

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

The specific behavior is defined in your project's `atomi_release.yaml` and reflected in `CommitConventions.md`.

## Release behaviour per type

Each type's release level is the `scopes.*.release` value on its entry in
`atomi_release.yaml`, surfaced in the generated `CommitConventions.md`. Read
those rather than a copy here, which would drift the moment a type's level
changes.

## Breaking Changes

To indicate a breaking change, add `!` after the type/scope or add `BREAKING CHANGE:` footer:

```
feat!: remove deprecated behavior

or

feat: add replacement behavior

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
