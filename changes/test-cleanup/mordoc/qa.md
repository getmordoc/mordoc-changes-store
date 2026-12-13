# Test cleanup: QA Plan

**Change:** `test-cleanup`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Run `npm test`: the lint check, the build tests and the browser tests.
- Compare the list of test names with `npx playwright test --list` and `node --test` on the branch before the change.

## Test Coverage
- **AC-001:** `npm test` passes. Every test name from before the change is still listed, apart from the tests moved to another file, which are listed there.
- **AC-002:** Changing the expected font size of the h1, by hand, makes the test fail with the expected and found size; the change is undone afterwards.
