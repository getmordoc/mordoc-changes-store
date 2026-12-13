# Test cleanup: Tasks

**Change:** `test-cleanup`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002, FR-003, FR-004): Clean up the browser tests**

  Share the helpers in `helpers.ts`, check styles with Playwright's checks, wait for signals instead of time, give every check a clear failure, and put each test and helper in its place.

- [x] **T-002 (FR-001, FR-003, FR-004): Clean up the build tests**

  Split `validation.test.ts` by topic with one shared build of the `links` site, compare the problems of the `api-names` site with an `expected.txt`, use the shared test site paths, and fix the comments.
