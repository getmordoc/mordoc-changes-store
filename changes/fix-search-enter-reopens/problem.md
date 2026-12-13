# Search window reopens after Enter opens a result

## Problem
When a reader picks a search result with the Enter key, the page of the result opens, but the search window stays on screen, now empty. The reader has to press Escape or click outside it. A result picked with the mouse closes the search window as expected.

## Steps to Reproduce
mordoc 2.2.0 (the search code on main is the same as in the `v2.2.0` tag), the components example site built with `npm --prefix examples/components run build` and served with `test/e2e/serve.ts`, Chromium through Playwright.

1. Open the home page.
2. Click the search field in the header.
3. Type `table`, and wait for the results.
4. Press Enter.
- **What happens:** The browser goes to `/guide/text#a-table`, and the search window is open, with an empty search field that has focus. The header's search button received one `click` event during the Enter key press.
- **What should happen:** The browser goes to `/guide/text#a-table`, and the search window is closed.

## Cause
- In `src/app/layout/header/SearchModal.tsx`, `handleKeyDown` calls `openResult` on Enter but doesn't call `preventDefault()` on the event. `openResult` calls `onClose`, so React unmounts the dialog during the `keydown` handler, and `use-modal-dialog.ts` closes the `<dialog>`. The browser then returns focus to the element focused before the dialog opened: the header's search button in `SearchBar.tsx`. The browser's default action for that Enter key press then activates the focused element, the search button, which clicks it and opens a new search window. The new window mounts anew, so its field is empty.
- This explains why only Enter fails: a mouse click on a result calls `preventDefault()` and has no key press left to activate the search button.

## Severity and Priority
- **Severity:** Medium: every keyboard user who opens a search result must close the search window again before they can read the page. Nothing is lost, and the page does open.
- **Priority:** In the next release, 2.3.0, because 2.2.0 has the bug and the keyboard is the main way to use the search window.
