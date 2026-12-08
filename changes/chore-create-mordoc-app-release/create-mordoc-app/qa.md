# Release create-mordoc-app with one click: QA Plan

**Change:** `chore-create-mordoc-app-release`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Check the workflow files with `actionlint` before each push.
- Before the merge, run the release's check by hand on a computer: `npm pack`, then create `my-docs` from the packed file and run `npm run build` in it, with the Node.js version in `.nvmrc`.
- The workflows only run on GitHub, so they are tested there: the labels on the first pull request after the merge, the full release with the first new version, 1.4.0, and the stop check right after it.
- Creating a site with `npx create-mordoc-app my-docs` keeps working as before.

## Test Coverage
- **AC-001:** After the merge, "Create release" shows a "Run workflow" button on the Actions tab; started on another branch, the job is skipped.
- **AC-002:** The first release, 1.4.0, is on npm with provenance pointing to the release run and its commit in `getmordoc/create-mordoc-app`, and `npx create-mordoc-app@1.4.0 my-docs` creates a site that `npm run build` builds.
- **AC-003:** Release `v1.4.0` exists with tag `v1.4.0` on the released commit, and its notes list every pull request merged before it, grouped by type. The first pull request opened after the merge gets the label of its branch prefix.
- **AC-004:** After release 1.4.0, started again before the version is raised, the release stops before the check with a message that 1.4.0 exists, and nothing new is on npm or GitHub. A failing check stops the release before publishing: on a computer, removing `template` from `files` in `package.json` makes the check fail, and the job's step order puts the check before `npm publish`.
- **AC-005:** After release 1.4.0, branch `chore-bump-version-to-1.5.0` exists and changes only the version in `package.json` to 1.5.0; the pull request opened from it gets the `chore` label.
