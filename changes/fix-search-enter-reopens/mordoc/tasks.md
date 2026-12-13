# Search window reopens after Enter opens a result: Tasks

**Change:** `fix-search-enter-reopens`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002): Stop Enter from reaching the search button**

  When the reader presses Enter on a selected result, cancel the key press before the search window opens the result and closes, so it can't press the header's search button that gets focus next. Enter without a selected result stays as it is.

- [x] **T-002 (FR-001, FR-002, NFR-001): Test picking a search result with the keyboard and the mouse**

  Add browser tests on the components example site for Enter on a result, a click on a result, and Enter when nothing matches, as `qa.md` lists them.
