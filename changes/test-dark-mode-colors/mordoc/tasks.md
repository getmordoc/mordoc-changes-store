# Dark mode color tests: Tasks

**Change:** `test-dark-mode-colors`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [ ] **T-001 (FR-001): Run the existing browser tests once, in light mode**

  Remove the light and dark projects, store the light theme before each page loads, and remove the dark mode values and checks from the existing tests.

- [ ] **T-002 (FR-002): Check that every text changes its colors in dark mode**

  Add a helper that opens a page in a given theme, a helper that gives the colors of each visible text, and a test file that compares them in light and dark mode on every page, in the search and in the mobile menu.
