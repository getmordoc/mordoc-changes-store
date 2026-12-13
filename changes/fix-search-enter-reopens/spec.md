# Search window reopens after Enter opens a result: Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** When the reader picks a search result with the Enter key, the page of the result opens and the search window is closed.
- **AC-002:** When the reader picks a search result with the mouse, the page of the result opens and the search window is closed, as before.
- **AC-003:** When the reader presses Enter in the search window with no result to pick, the search window stays open with its text.

## Functional Requirements

### FR-001: Opening a result with Enter
When the reader presses Enter in the search field while a result is selected, the site opens that result's page or section and closes the search window. The same key press does nothing else.

- The key press does not reach the element that gets focus after the search window closes, such as the search button in the header. It does not open the search window again.

### FR-002: Enter without a result
When the reader presses Enter in the search field and there is no result, such as before the results arrive or when nothing matches, the search window stays open, and the search field keeps its text and focus.

## Non-Functional Requirements

### NFR-001: Keyboard accessibility
A reader who uses only the keyboard can open the search window, type a query, pick a result with the arrow keys and Enter, and read the result's page, with no extra key press to close the search window.

## Boundaries
- None

## Constraints
- None

## Risks
- None

## Open Issues
- None
