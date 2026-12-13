# Test cleanup: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** A contributor who runs `npm test` sees every test that ran before this change pass, with the same behavior checked.
- **AC-002:** A contributor who reads a failing check sees what was expected and what was found, not only `false`.

## Functional Requirements

### FR-001: One helper for each task
Each task the tests repeat, such as opening a page, searching the site or reading how far the page is scrolled, has one helper that every test uses.

### FR-002: Checks that wait for a signal
A browser test waits until what it checks is shown, or stands still, never for a fixed time.

- Searching keeps its retry every 100 ms, because the page adds its listener only after it has loaded.

### FR-003: Clear failures
A failing check says what was expected and what was found.

### FR-004: One topic per file
Each test file tests one topic, and its first comment says which.

## Non-Functional Requirements

### NFR-001: Test time
The tests take no more time than before this change.

## Boundaries
- None

## Constraints
- None

## Risks
- None

## Open Issues
- None
