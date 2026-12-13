# Search window reopens after Enter opens a result: Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- **FR-001:**
  - `handleKeyDown` in `src/app/layout/header/SearchModal.tsx` calls `e.preventDefault()` on Enter when a result is selected, before it calls `openResult`.
  - The comment of `handleKeyDown`'s Enter branch says that the key press must not reach the search button that gets focus when the dialog closes.
- **FR-002:**
  - `handleKeyDown` leaves an Enter without a selected result as it is now: it does not call `openResult`.
- **NFR-001:**
  - `test/e2e/search.spec.ts` covers picking a result with the keyboard and with the mouse on the built components example site.

## Decisions
- **D-001:** Cancel the Enter key press in the search field with `preventDefault()`, because the key press's default action is what clicks the search button, and canceling it at its source fixes every element that may get focus next. Rejected: closing the dialog later, such as in a `setTimeout` or on `keyup`, which keeps the window open for a moment and still depends on timing; and ignoring clicks on the search button just after the dialog closes, which hides the cause.
- **D-002:** Leave Enter without a selected result unchanged, because the search field is in no form, so its default action does nothing visible, and canceling it is not needed for FR-002.
