# Fix failing tests: QA Plan

**Change:** `fix-failing-tests`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Build tests in `test/build/validation.test.ts`, with Node's test runner, on the test sites in `test/build/`. Browser tests in `test/e2e/api-reference.spec.ts` and `test/e2e/accessibility.spec.ts`, with Playwright, on the built components example site.
- The tests of AC-001 and AC-002 fail without the fix: before the fix is built, run them on Windows on the code of `main`, and record how they fail.
- The checks run on Windows, and on the CI server through the pull request. On Windows, run the build tests before the fix of AC-002 with a time limit, such as `timeout 120`, because the run doesn't end.
- What the changed tests check stays as it is: the existing build and browser tests keep passing, in both projects, `light` and `dark`.
- After the build tests on Windows, no `mordoc dev` process is left running, and no `mordoc-*` folder made by the run is left in the temporary folder.
- Commands: `npm run check` and `npm test`.

## Test Coverage
- **AC-001:** The error for a missing spec, following step 1 of the steps to reproduce:
  - The existing test "an OpenAPI file that cannot be loaded is reported in the list, without a stack" passes on Windows and on the CI server: the build's error names `api/specs/missing.yaml`. Without the fix, it fails on Windows.
- **AC-002:** The preview tests, following step 3 of the steps to reproduce:
  - The 4 tests in `test/build/validation.test.ts` that start the preview pass on Windows, and `npm run test:build` ends. Without the fix, they fail with `EPERM` when they delete their folder, and the run doesn't end.
  - They keep passing on the CI server.
- **AC-003:** Opening the search:
  - "a search result for a nested field shows the field at the top of the content" and "search tells screen readers which result is selected" open the search with `openSearch`, and pass on Windows and on the CI server.
