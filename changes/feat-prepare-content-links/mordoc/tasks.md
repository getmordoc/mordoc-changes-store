# Prepare content links: Tasks

**Change:** `feat-prepare-content-links`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001): Make the page paths lowercase**

  Give every page, also a fallback page, its path in lowercase, with the language in lowercase too, and let the app find the language in a lowercase path.

- [x] **T-002 (FR-001): Test the lowercase page paths**

  Add the site `test/build/links/` with the pages of AC-001 in `qa.md`, and test that the build gives their folders and sitemap entries in lowercase, and the language of the `pt-br` page.

- [x] **T-003 (FR-002, FR-003, FR-004, FR-005, FR-006): Prepare the links in pages**

  Find the files in `public` and the route prefixes of the APIs, and prepare each link in a page, a `link` tag, a `button` and a `card`: give an error for a link without a slash at the start or to no page, and make the other content links lowercase, also in a page saved in the preview.

- [x] **T-004 (FR-002, FR-003, FR-004, FR-005, FR-006): Test the links in pages**

  Add the unit tests of `qa.md` for one link, the page links of AC-002 to `test/build/links/`, and the page links of AC-003 and AC-004 to `test/build/errors/` with their errors in `expected.txt`.

- [x] **T-005 (FR-002, FR-003, FR-004, FR-005, FR-006): Prepare the links in the navigation, the header and the footer**

  Prepare the links in the side and top navigation, the header and the footer lines, with the same rules as in pages, change the footer lines in the translations in the same way, and do it again in the preview after one of these files is saved.

- [x] **T-006 (FR-002, FR-003, FR-004, FR-005, FR-006): Test the links in the navigation, the header and the footer**

  Add the unit tests of `qa.md` for the navigation and the footer, the links of AC-002 in the navigation, the header and the footer to `test/build/links/`, and those of AC-003 to `test/build/errors/` with their errors in `expected.txt`.
