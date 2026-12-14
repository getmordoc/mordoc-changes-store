# Release create-mordoc-app with one click

## Description
As a Mordoc maintainer, I want to release a new version of create-mordoc-app with one click, so that every release is checked, published and documented the same way as a release of Mordoc.

## Why
- A release of create-mordoc-app is done by hand: publishing to npm from a maintainer's computer, with a personal npm login. The repository has no tags and no releases on GitHub, so nobody can see what each version contains.
- Mordoc is already released with one click (chore-release-workflow), and both packages are maintained by the same people, so the same steps for both save time and mistakes.
- Every version on npm can be traced back to the code it was built from, and no maintainer needs a personal npm token to publish.

## What
- A release action on GitHub that checks the main branch, publishes the version to npm, and creates its tag and release.
- Release notes generated from the pull requests in the version, grouped by type.
- After a release, a branch that raises the minor version for the work that follows, ready for a pull request.
- The settings on npm and GitHub that let the release action publish to npm.
