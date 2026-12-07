# Fix failing tests

## Problem
Three tests fail for reasons other than the code they test:

1. **Spec path on Windows:** the build test "an OpenAPI file that cannot be loaded is reported in the list, without a stack" fails on Windows. The error names the missing spec as `api\specs\missing.yaml`, and the test expects `api/specs/missing.yaml`.
2. **Ctrl+K pressed too soon:** the browser test "a search result for a nested field shows the field at the top of the content" sometimes fails on the CI server. The Ctrl+K press is lost, so the search dialog never opens. It failed on `main` at `c00506e` and passed on fix-api-deep-link-scroll at `11fb01b`, and both commits have the same code.
3. **Temporary folder deleted on Windows:** each build test that starts the preview fails on Windows when it deletes its temporary site folder. After that, the preview keeps running and `npm run test:build` never ends.

## Steps to Reproduce
Seen with Mordoc at `c00506e`, Node 24.23, Playwright 1.65, on Windows 11 and on the CI server (`ubuntu-latest`).

1. On Windows, in `test/build/missing-api`, run `node ../../../bin/cli.js build`.
   - **What happens:** The build prints `config/api.yaml: API "shop" declares spec "missing.yaml", but api\specs\missing.yaml does not exist.` The test's pattern `/api\/specs\/missing\.yaml does not exist/` doesn't match it.
   - **What should happen:** The message names the spec with forward slashes, `api/specs/missing.yaml`, on every system, like the `config/api.yaml` at the start of the same message.
2. Build the components example site and serve it as `playwright.config.ts` does. In a Playwright script, before the page loads, make `MessagePort.prototype.postMessage` send each message 1 second late. React schedules its work with these messages, so the page now hydrates after its `load` event, as on a slow machine. Open `/`, press Ctrl+K as soon as `page.goto` returns, and wait 3 seconds.
   - **What happens:** The search dialog doesn't open, on every run. Without the delay, it opens. On the CI server the test fails with `locator.fill: Test timeout of 30000ms exceeded`, waiting for `getByRole('dialog').getByRole('combobox')`.
   - **What should happen:** The test presses Ctrl+K only after the page can open the search, and passes on every run.
3. On Windows, run `node --test --test-name-pattern="reports the links in a navigation file again" test/build/validation.test.ts`.
   - **What happens:** The test fails with `EPERM, Permission denied: 'C:\Users\...\Temp\mordoc-links-YrjRoU'`, and the run doesn't end: it was stopped after 120 seconds.
   - **What should happen:** The test stops the preview, deletes the folder, and the run ends.

## Cause
- **Spec path on Windows:** `src/core/openapi/spec-loader.ts:73` writes the path in the message with `join(SPEC_DIR, entry.spec)`. `join` uses the system's separator, a backslash on Windows, and `SPEC_DIR` is itself `join('api', 'specs')`.
- **Ctrl+K pressed too soon:** the built pages are hydrated with `hydrateRoot` (`src/app/main.tsx:108`). The header shows before React runs, but the Ctrl+K listener is added only in a `useEffect` of `App` (`src/app/App.tsx:100-109`), after hydration. `hydrateRoot` hydrates in later tasks, so on a slow machine the page's `load` event can come first. `findSearchResult` (`test/e2e/api-reference.spec.ts:87-94`) presses Ctrl+K as soon as `page.goto('/')` returns, which happens at `load`. A press before the listener exists does nothing, and React doesn't replay it. The test fails only when the machine is slow at that moment, which is why the same code passed on one run and failed on the next. The test "search tells screen readers which result is selected" (`test/e2e/accessibility.spec.ts:70-75`) presses Ctrl+K the same way, after `openPage`. `openPage` only checks the theme class, which a script sets before React runs, so that test can fail the same way.
- **Temporary folder deleted on Windows:** `copySite` (`test/build/test-sites.ts:62`) registers `t.after` to delete the folder, then `startPreview` (`test/build/validation.test.ts:90`) registers `t.after` to stop the preview. `node:test` runs `t.after` hooks in the order they were registered, so the folder is deleted while the preview still runs in it. Windows doesn't delete a folder that a running process uses, so `rmSync` throws `EPERM`. When a hook throws, `node:test` runs no later hook, so `server.kill()` never runs. The preview keeps running, and its open output keeps the test run from ending.

## Severity and Priority
- **Severity:** Medium, for the people who work on Mordoc. No reader of a built site is affected. On Windows, `npm test` can't pass and never ends. On the CI server, a change can fail at random and be blocked or rerun. The backslash in the error message is a small flaw that Windows authors see.
- **Priority:** Before the next change is merged, because each run on `main` and each pull request can fail for no reason, and nobody can run the tests on Windows.
