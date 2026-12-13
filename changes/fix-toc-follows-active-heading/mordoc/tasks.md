# Table of contents doesn't follow the marked heading: Tasks

**Change:** `fix-toc-follows-active-heading`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002): Scroll the box to the marked entry**

  When the marking moves to an entry outside the table of contents box, scroll only the box, smoothly, by the least distance that shows the entry wholly. An entry already inside the box, or a box scrolled by hand, stays as it is.

- [x] **T-002 (FR-003): Keep the box still while a click scrolls the article**

  When the reader clicks an entry, stop the box from following the marking until the article has stopped scrolling for 150 milliseconds, or for 150 milliseconds after a click that doesn't scroll it.

- [x] **T-003 (FR-001, FR-002, FR-003): Add sections to the code page**

  Add sections for CSS, HTML, SQL, Diff, JSX and TSX at the end of the code page of the components example site, each with one sentence and a short code block, so the tests have a table of contents that overflows its box and headings that can all be marked.

- [x] **T-004 (FR-001, FR-002, FR-003): Test the box following the marked entry**

  Add browser tests on `/guide/code` of the components example site in a short window, for scrolling down and up, an entry already in view, the article's place, a scroll of the box by hand, and a click on an entry, as `qa.md` lists them.
