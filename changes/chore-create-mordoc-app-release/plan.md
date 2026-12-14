# Release create-mordoc-app with one click: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `create-mordoc-app`, in `.github/` and `package.json`, from the files of chore-release-workflow in `mordoc`.
- **FR-001:**
  - `.github/workflows/release.yml`, named "Create release", starts on `workflow_dispatch` and runs only on `refs/heads/main`.
  - The version is read from `package.json`; the tag is `v<version>`.
  - `package.json` has version `1.4.0`, the first version the release publishes, because 1.3.1 is already on npm.
- **FR-002:**
  - `actions/setup-node` takes the Node.js version from `.nvmrc`, without the npm cache, because the repository has no `package-lock.json`.
  - The job runs `npm pack` and creates `my-docs` in a temporary folder with `npm exec --package=<packed file> -- create-mordoc-app my-docs`.
  - The job runs `npm run build` in `my-docs`.
  - `npm publish` runs after the build.
  - `gh release create v<version> --target <commit> --title v<version> --generate-notes` runs after `npm publish`.
- **FR-003:**
  - Before the check, the job stops with an error that names the tag or package when tag `v<version>` exists on GitHub or `create-mordoc-app@<version>` exists on npm.
  - `concurrency` lets one release run at a time.
- **FR-004:**
  - `.github/workflows/label.yml` runs on `pull_request_target` and labels each pull request with `actions/labeler`.
  - `.github/labeler.yml` maps the branch prefixes `feat-`, `fix-`, `refactor-`, `perf-`, `test-`, `docs-` and `chore-` to labels of the same names.
- **FR-005:**
  - `.github/release.yml` groups the generated notes by these labels, with the rest under "Other changes".
- **FR-006:**
  - After the release, the job runs `npm version minor --no-git-tag-version` on a branch `chore-bump-version-to-<next version>`, commits only `package.json`, and pushes the branch.
- **NFR-001:**
  - `package.json` has `repository.url` `git+https://github.com/getmordoc/create-mordoc-app.git`.
  - The GitHub environment `release` in `getmordoc/create-mordoc-app` allows deployments only from `main`, and the job runs in it.
  - The `create-mordoc-app` package on npm trusts `release.yml` in `getmordoc/create-mordoc-app`, environment `release`, as a trusted publisher.
  - The job has `id-token: write`, and publishes with the npm of Node.js 24, which is 11.5.1 or later.
- **NFR-002:**
  - The job has `timeout-minutes: 15`.

## Decisions
- **D-001:** npm trusted publishing, because no token has to be stored or renewed, and npm adds provenance on its own. Rejected: an `NPM_TOKEN` secret.
- **D-002:** Check the packed file instead of the repository's folder, because it holds only the files that npm publishes, so a file missing from `files` in `package.json` fails the check. Rejected: running `bin/create.js` from the repository.
- **D-003:** Publish to npm before the tag and release, because a failed publish then leaves nothing on GitHub. Rejected: tag and release first.
- **D-004:** The workflow pushes the version branch with its own token and the maintainer opens the pull request, because GitHub Actions may not create or approve pull requests in `getmordoc`. Rejected: a GitHub App or personal token.
- **D-005:** The GitHub environment `release`, limited to `main`, because a workflow can be started on any branch and its own branch check can be removed there. Rejected: only the branch check in the workflow.
- **D-006:** Copy Mordoc's workflow files instead of sharing them as a reusable workflow, because the two releases differ in their check and in the files the version branch commits. Rejected: a reusable workflow in `mordoc`.
