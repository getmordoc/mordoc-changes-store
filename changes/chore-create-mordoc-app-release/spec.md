# Release create-mordoc-app with one click: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The maintainer can release a new version of create-mordoc-app with one click on GitHub.
- **AC-002:** Users can create a site with the new version from npm, with `npx create-mordoc-app@<version> my-docs`.
- **AC-003:** Users can see on GitHub what each version contains.
- **AC-004:** The maintainer sees a release stop before anything is published when something is wrong.
- **AC-005:** After a release, the maintainer gets a branch that raises the minor version, to open a pull request from.

## Functional Requirements

### FR-001: Starting a release
A maintainer starts a release by hand with a "Create release" button on GitHub. The release runs on the main branch and uses the version in `package.json` there.

- A release started on any other branch does nothing.

### FR-002: Checking and publishing a release
A release first checks the package, then publishes the version to npm, then adds its tag and release on GitHub.

- The check packs the package as npm would publish it, creates a site named `my-docs` with it, and builds that site.
- The tag and the release are named `v<version>`, such as `v1.4.0`, and point to the released commit.

### FR-003: Stopping a release
A release stops before it publishes anything when the check fails, or when the version already exists on npm or as a tag on GitHub.

- The release says which of these stopped it.
- Only one release runs at a time.

### FR-004: The type of each pull request
Every pull request is marked with its type, taken from the start of its branch name: feat, fix, refactor, perf, test, docs or chore.

### FR-005: Release notes
The release notes list every pull request merged since the previous release, grouped by type. Pull requests without a type are listed under "Other changes".

- The first release lists every pull request merged before it.

### FR-006: Raising the version after a release
After a release, the release creates a branch `chore-bump-version-to-<next version>` that raises the minor version and resets the patch number to 0, such as from 1.4.0 to 1.5.0.

- The branch changes only the version in `package.json`.

## Non-Functional Requirements

### NFR-001: Publishing without stored credentials
Publishing to npm needs no password or token stored in GitHub. npm shows for each version the release run and the commit it was built from.

- Only a release from the main branch can publish.
- The repository address in `package.json` is `https://github.com/getmordoc/create-mordoc-app`, because npm refuses to publish with provenance when it differs from the repository the release runs from.

### NFR-002: Duration of a release
A release takes at most 15 minutes.

## Boundaries
- The Mordoc package and its release action, made in chore-release-workflow, stay as they are.

## Constraints
- The main branch changes only through pull requests.

## Risks
- The release notes are only as clear as the pull request titles.
- An owner of the create-mordoc-app package on npm has to allow publishing from GitHub once.
- The check needs the latest Mordoc from npm, so a broken Mordoc version stops a release of create-mordoc-app.

## Open Issues
- Agree who may start a release.
