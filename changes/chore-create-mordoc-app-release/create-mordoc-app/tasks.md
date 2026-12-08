# Release create-mordoc-app with one click: Tasks

**Change:** `chore-create-mordoc-app-release`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, NFR-001): Prepare `package.json` for the first release**

  Point the repository address to `getmordoc/create-mordoc-app`, so npm accepts a publish from its release, and raise the version to 1.4.0, because 1.3.1 is already on npm.

- [x] **T-002 (FR-004): Label each pull request with its type**

  Add the label workflow and its settings, so each pull request gets the label of its branch prefix.

- [x] **T-003 (FR-005): Group the release notes by type**

  Add the release notes settings, so the generated notes list the pull requests under the label of their type, and the rest under "Other changes".

- [x] **T-004 (FR-001, FR-002, FR-003, NFR-002): Add the release workflow**

  Add "Create release": start on main, stop when the version exists, pack the package, create and build a site with it, publish to npm, then add the tag and release, all within 15 minutes.

- [x] **T-005 (FR-001, FR-002, FR-003): Test the release workflow before the merge**

  Run the check by hand: a site created from the packed file builds, and the check fails without `template` in `files`.

- [x] **T-006 (FR-006): Push a branch that raises the minor version**

  Let the release workflow push `chore-bump-version-to-<next version>`, which changes only the version in `package.json`.

- [x] **T-007 (NFR-001): Limit the GitHub environment `release` to `main`**

  A repository admin creates the environment `release` in `getmordoc/create-mordoc-app`, with a deployment branch rule that allows only `main`.

- [x] **T-008 (NFR-001): Trust the release workflow on npm**

  After the merge, when `release.yml` is on `main`, an owner of the `create-mordoc-app` package on npmjs.com adds a trusted publisher under the package's Settings: GitHub Actions, organization `getmordoc`, repository `create-mordoc-app`, workflow `release.yml`, environment `release`, allowed actions `npm publish` on and `npm dist-tag` off. The owner adds it at most 2 days before the first release, because npm removes a trusted publisher that has not published within 2 days.

- [ ] **T-009 (FR-001 to FR-006, NFR-001): Test the first release on GitHub**

  After the merge, release 1.4.0 and run every check in `qa.md` that needs GitHub: the button, the package and its provenance on npm, the tag and notes, the stop on an existing version, the version branch, and the labels.
