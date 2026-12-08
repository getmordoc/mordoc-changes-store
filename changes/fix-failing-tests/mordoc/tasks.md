# Fix failing tests: Tasks

**Change:** `fix-failing-tests`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001): See the test of a missing spec fail without the fix**

  Run the existing test for a missing spec of AC-001 in `qa.md` on Windows on the code before the fix, and record how it fails.

- [x] **T-002 (FR-001): Show the path of a missing spec with forward slashes**

  Make the path shown to the author once for each spec, and use it in the error for a missing spec and for a loaded spec. The test of T-001 passes.

- [x] **T-003 (FR-002): Stop the preview before deleting its folder**

  Run the cleanups of a build test in the reverse order of their registration, and all of them when one fails. Copying a test site and starting the preview register their cleanups this way, and stopping the preview waits for its process to end. Before the change, record how the preview tests fail on Windows; after it, they pass, and `npm run test:build` ends.

- [x] **T-004 (FR-003): Open the search only when the page can open it**

  Add `openSearch`, which presses Ctrl+K every 100 ms until the search shows, and open the search with it in both tests of AC-003 in `qa.md`. Both tests pass.
