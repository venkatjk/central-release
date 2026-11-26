# central-release

Shared semantic version check and tagging for product repositories.

## What it does

| Event in the calling repo | Result |
|---|---|
| Pull request into `main` | Fails if `CHANGELOG.md` has no `## [X.Y.Z] - YYYY-MM-DD` entry (with a bullet) for the version the commits imply |
| Push to `main` | Creates and pushes annotated tag `vX.Y.Z` on that commit, if the changelog matches |

Version rules come from commit messages since the highest `vX.Y.Z` tag:

- `BREAKING CHANGE:` footer or `type!:` at the start of a line → major
- `feat:` at the start of a line → minor
- anything else → patch
- no tags yet → `1.0.0`

## Using it from a product repo

Add `.github/workflows/release.yml` to the product repo:

```yaml
name: Semantic release

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    uses: venkatjk/central-release/.github/workflows/release.yml@main
    permissions:
      contents: write
```

The calling repo needs `CHANGELOG.md` in its root. Its main-branch protection should require the `Check version and changelog` check.

## Access

- If this repo is private, product repos in other organisations or without access to it cannot call the workflow or check out its scripts. Make it internal or public, or grant access in the repo's Actions settings.
- Tag creation uses the calling repo's `GITHUB_TOKEN`, so the calling repo must allow `github-actions[bot]` to push `v*` tags (see its tag protection settings).

## Files

| File | Purpose |
|---|---|
| `.github/workflows/release.yml` | Reusable workflow called by product repos |
| `scripts/release.sh` | Calculates the version, checks the changelog, creates and pushes the tag |
