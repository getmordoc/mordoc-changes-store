# Dark mode color tests: Tasks

**Change:** `test-dark-mode-colors`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001): Run the existing browser tests once, in light mode**

  Remove the light and dark projects, store the light theme before each page loads, and remove the dark mode values and checks from the existing tests.

- [x] **T-002 (FR-002): Check that every text gets another background in dark mode**

  Add a helper that opens a page in a given theme, a helper that gives the background of each visible text, and a test file that compares them in light and dark mode on every page, in the search and in the mobile menu.
