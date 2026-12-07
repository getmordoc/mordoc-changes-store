# Fix failing tests: QA Plan

**Change:** `fix-failing-tests`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Build tests in `test/build/validation.test.ts`, with Node's test runner, on the test sites in `test/build/`. Browser tests in `test/e2e/api-reference.spec.ts` and `test/e2e/accessibility.spec.ts`, with Playwright, on the built components example site.
- Each test of AC-001 to AC-003 fails without the fix: before the fix is built, run it on the code of `main`, and record how it fails.
- The checks run on Windows, and on the CI server through the pull request. On Windows, run the build tests before the fix of AC-002 with a time limit, such as `timeout 120`, because the run doesn't end.
- What the changed tests check stays as it is: the existing build and browser tests keep passing, in both projects, `light` and `dark`.
- After the build tests on Windows, no `mordoc dev` process is left running, and no `mordoc-*` folder made by the run is left in the temporary folder.
- Commands: `npm run check` and `npm test`.

## Test Coverage
- **AC-001:** The error for a missing spec, following step 1 of the steps to reproduce:
  - The existing test "an OpenAPI file that cannot be loaded is reported in the list, without a stack" passes on Windows and on the CI server: the build's error names `api/specs/missing.yaml`. Without the fix, it fails on Windows.
  - A new build test copies the `missing-api` site, and changes its spec in `config/api.yaml` to `shop\missing.yaml`: the build's error names `api/specs/shop/missing.yaml`, on every system. Without the fix, it fails on the CI server too, which keeps the backslash in the name.
- **AC-002:** The preview tests, following step 3 of the steps to reproduce:
  - The 4 tests in `test/build/validation.test.ts` that start the preview pass on Windows, and `npm run test:build` ends. Without the fix, they fail with `EPERM` when they delete their folder, and the run doesn't end.
  - They keep passing on the CI server.
- **AC-003:** Opening the search, following step 2 of the steps to reproduce:
  - "a search result for a nested field shows the field at the top of the content" and "search tells screen readers which result is selected" make the page hydrate 1 second after its `load` event, and pass. With that delay and without `openSearch`, both fail on every run, because the search doesn't open.
