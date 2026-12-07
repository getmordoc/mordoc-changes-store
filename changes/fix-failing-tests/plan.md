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
  - `test/e2e/helpers.ts` exports `delayHydration(page)`. Before the page loads, it makes `MessagePort.prototype.postMessage` send each message that the page sends before its `load` event 1 second late.
  - `test/e2e/helpers.ts` exports `openSearch(page)`. It presses `ControlOrMeta+k` until the search dialog's combobox is visible, and gives the dialog.
  - `findSearchResult` in `test/e2e/api-reference.spec.ts` opens the search with `openSearch`.
  - The test "a search result for a nested field shows the field at the top of the content" calls `delayHydration` before it opens `/`.
  - The test "search tells screen readers which result is selected" in `test/e2e/accessibility.spec.ts` calls `delayHydration` before it opens `/`, and opens the search with `openSearch`. It still checks that the combobox has the focus.

## Decisions
- **D-001:** The error uses the path that `shownPath` already shows the author, because then a spec has one shown path in every message, with forward slashes like `config/api.yaml`. Replacing the backslashes also covers a spec that the author wrote with one, such as `shop\v1.yaml`. Rejected: joining the path with `path.posix.join`, which keeps such a backslash; and changing `SPEC_DIR` to `'api/specs'`, which also changes the path that `access` checks on the system.
- **D-002:** The test cleanups run in reverse order through `whenTestEnds`, because a cleanup registered later can use what an earlier one made: the preview runs in the folder that `copySite` made, so it must stop first. Running every cleanup when one throws keeps a failed delete from leaving the preview running. Rejected: having each test stop the preview itself, which a failing assertion skips; and catching the error of the delete, which leaves the folder behind.
- **D-003:** The preview's cleanup waits for the process to exit, because Windows frees the folder only when the process has ended, and `kill()` returns before that. Rejected: retrying the delete with `rmSync`'s `maxRetries`, which waits for a fixed time instead of for the process.
- **D-004:** `openSearch` presses Ctrl+K again until the dialog shows, because the test can't see when the app has added its listener. It repeats an action until the page is ready, and the cause, a press before hydration, is known; the test itself isn't retried. Pressing Ctrl+K again is safe: it only opens the search, and never closes it. Rejected: a `data-hydrated` attribute that the app sets after hydration, which adds code to the app only for the tests, against the boundary in spec.md; and reading React's internal properties of the page's elements, which a React update can change.
- **D-005:** `delayHydration` delays `MessagePort` messages, because React's scheduler uses them to run the hydration in later tasks, and the delay pushes the hydration past the page's `load` event on every run. Only the messages sent before `load` are late, because React renders everything with these messages: with every message late, each step after hydration, such as opening the search or expanding a field, would wait 1 second too, and change the timing of the scroll tests. Without the fix, both tests then fail; with it, they pass. The risk in spec.md, that a later React version schedules its work another way, is accepted: the tests then still pass, and only lose their protection. Rejected: slowing the CPU, which lost the press in only 1 of 10 runs; and delaying the app's scripts, which also delays the `load` event, so `page.goto` waits for them.
- **D-006:** `delayHydration` and `openSearch` go in `test/e2e/helpers.ts`, because both test files use them. `slowDownCpu` stays in `api-reference.spec.ts`, because only that file uses it.
