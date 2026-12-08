# Fix failing tests: Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001:**
  - The loop over the specs in `src/core/openapi/spec-loader.ts` makes the path it shows the author once, at its start, as `shownPath` makes it now: `api/specs/` and the spec, with each backslash replaced by a slash.
  - The error for a missing spec and the `shownPath` of a loaded spec both use that path.
  - `SPEC_DIR` and the path that `access` checks stay as they are.
- **FR-002:**
  - `test/build/test-sites.ts` exports `whenTestEnds(t, cleanup)`. It keeps the cleanups of a test in a list, and runs them when the test ends in the reverse order of their registration. When a cleanup fails, it still runs the cleanups after it, and then fails the test with the error of the first cleanup that failed.
  - `copySite` deletes its folder with `whenTestEnds` instead of `t.after`.
  - `startPreview` in `test/build/validation.test.ts` stops the preview with `whenTestEnds` instead of `t.after`. Its cleanup kills the preview and waits for its process to exit, unless it has already exited.
- **FR-003:**
  - `test/e2e/helpers.ts` exports `openSearch(page)`. While the search dialog's combobox isn't visible, it presses `ControlOrMeta+k` and waits 100 ms. Then it gives the dialog.
  - `findSearchResult` in `test/e2e/api-reference.spec.ts` opens the search with `openSearch`.
  - The test "search tells screen readers which result is selected" in `test/e2e/accessibility.spec.ts` opens the search with `openSearch`. It still checks that the combobox has the focus.

## Decisions
- **D-001:** The error uses the path that `shownPath` already shows the author, because then a spec has one shown path in every message, with forward slashes like `config/api.yaml`. Replacing the backslashes also covers a spec that the author wrote with one, such as `shop\v1.yaml`. Rejected: joining the path with `path.posix.join`, which keeps such a backslash; and changing `SPEC_DIR` to `'api/specs'`, which also changes the path that `access` checks on the system.
- **D-002:** The test cleanups run in reverse order through `whenTestEnds`, because a cleanup registered later can use what an earlier one made: the preview runs in the folder that `copySite` made, so it must stop first. Running every cleanup when one throws keeps a failed delete from leaving the preview running. Rejected: having each test stop the preview itself, which a failing assertion skips; and catching the error of the delete, which leaves the folder behind.
- **D-003:** The preview's cleanup waits for the process to exit, because Windows frees the folder only when the process has ended, and `kill()` returns before that. Rejected: retrying the delete with `rmSync`'s `maxRetries`, which waits for a fixed time instead of for the process.
- **D-004:** `openSearch` presses Ctrl+K every 100 ms until the search shows, because the test can't see when the app has added its listener. A retry is accepted here, because it repeats one key press until the page is ready, the cause is known, and the test itself isn't retried. It checks before each press, so it never presses while the search is open. When the search never shows, the test's time limit of 30 seconds ends the loop. Rejected: a `data-hydrated` attribute that the app sets after hydration, which adds code to the app only for the tests, against the boundary in spec.md; reading React's internal properties of the page's elements, which a React update can change; and delaying the page's hydration in the tests, which adds a mechanism that depends on how React schedules its work.
- **D-005:** `openSearch` goes in `test/e2e/helpers.ts`, because both test files use it. `slowDownCpu` stays in `api-reference.spec.ts`, because only that file uses it.
