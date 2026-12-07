# Fix failing tests: Specification

**Problem:** [problem.md](./problem.md)

## Acceptance Criteria
- **AC-001:** An author on Windows sees the missing spec named as `api/specs/missing.yaml` in the build's error, as on macOS and Linux.
- **AC-002:** A developer on Windows runs `npm run test:build`, and it ends with every test passed.
- **AC-003:** A developer sees the browser tests "a search result for a nested field shows the field at the top of the content" and "search tells screen readers which result is selected" pass on every run, also when the page hydrates after its `load` event.

## Functional Requirements

### FR-001: Paths in the error for a missing spec
When a spec in `config/api.yaml` doesn't exist, the build's error names its path with forward slashes on every system.

- A spec in a subfolder is named the same way: `api/specs/shop/v1.yaml`, not `api\specs\shop\v1.yaml`.

### FR-002: Stopping the preview in the build tests
A build test that starts the preview stops it before it deletes the test's temporary site folder, and the folder is deleted.

- When the preview has already stopped by itself, the test still deletes the folder.
- When deleting the folder fails, the preview is still stopped, so the test run ends.

### FR-003: Opening the search in the browser tests
The two browser tests in AC-003 open the search with Ctrl+K only when the page can open it, and still open it with Ctrl+K.

- Each test makes the page hydrate after its `load` event, as on a slow machine, and passes. A test that pressed Ctrl+K before the page could open the search would then fail on every run, not only on a slow one.

## Non-Functional Requirements

None

## Boundaries
- What the tests check stays as it is: only how they open the search, and how they stop the preview and delete its folder, change.
- The app's Ctrl+K shortcut and its hydration stay as they are.

## Constraints
- The tests keep using Node's test runner and Playwright.

## Risks
- The hydration delay of FR-003 depends on React scheduling its work with `MessagePort` messages. If a later React version schedules it another way, the delay no longer slows hydration, and the tests no longer catch a Ctrl+K pressed too early, but still pass.

## Open Issues
- None
