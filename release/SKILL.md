---
name: release
description: Cut a release — assemble the changelog from history since the last tag, tag the version, and draft release notes via the gh CLI. Git and gh.
argument-hint: [version, e.g. v1.4.0]
disable-model-invocation: true
allowed-tools: Read, Bash(git log:*), Bash(git tag:*), Bash(git describe:*), Bash(git status:*), Bash(gh release create:*)
---

# Cut a release

Prepare release $ARGUMENTS. If no version is given, propose one from the changes using semver and confirm it before tagging. Confirm you are on the intended release branch before tagging.

## Procedure

1. Determine the previous tag (`git describe --tags --abbrev=0`). Read `git log <prev>..HEAD`.
2. Group changes into a changelog by type (features, fixes, breaking). Reference PRs and issues where present.
3. Show the changelog and proposed tag; wait for confirmation.
4. Tag the version and create the release with notes (`gh release create`). Return the release URL.

Confirm before tagging. Do not release if the working tree is dirty or tests have not passed.
