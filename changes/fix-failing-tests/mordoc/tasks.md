# Fix failing tests: Tasks

**Change:** `fix-failing-tests`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001): Test the path of a missing spec, and see it fail without the fix**

  Add the build test of AC-001 in `qa.md` for a spec written with a backslash. Run it and the existing test for a missing spec on the code before the fix, and record how each one fails.

- [x] **T-002 (FR-001): Show the path of a missing spec with forward slashes**

  Make the path shown to the author once for each spec, and use it in the error for a missing spec and for a loaded spec. The tests of T-001 pass.

- [x] **T-003 (FR-002): Stop the preview before deleting its folder**

  Run the cleanups of a build test in the reverse order of their registration, and all of them when one fails. Copying a test site and starting the preview register their cleanups this way, and stopping the preview waits for its process to end. Before the change, record how the preview tests fail on Windows; after it, they pass, and `npm run test:build` ends.

- [x] **T-004 (FR-003): Make the page hydrate late in the search tests, and see them fail**

  Add the helper that makes the page hydrate after its `load` event, and call it in the two tests of AC-003 in `qa.md`. Run them, and record that both fail on every run.

- [x] **T-005 (FR-003): Open the search only when the page can open it**

  Add the helper that presses Ctrl+K until the search shows, and open the search with it in both tests. The tests of T-004 pass.
