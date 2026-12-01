# Comment the source files the same way: Tasks

**Change:** `chore-source-file-comments`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-005): Write the rules for comments**

  Add `CONTRIBUTING.md` with a section "Comments" that gives the header and the rules for documentation comments and for checking comments.

- [x] **T-002 (FR-001, FR-002, FR-003): Comment the files in src/types and bin**

  Give every source file in `src/types/` and `bin/` the header, and check its comments against the rules.

- [x] **T-003 (FR-001, FR-002, FR-003): Comment the files in src/core**

  Give every source file in `src/core/` the header, and check its comments against the rules.

- [x] **T-004 (FR-001, FR-002, FR-003): Comment the files in src/cli**

  Give every source file in `src/cli/` the header, and check its comments against the rules.

- [x] **T-005 (FR-001, FR-002, FR-003): Comment the files in src/app/components and src/app/layout**

  Give every source file in `src/app/components/` and `src/app/layout/` the header, and check its comments against the rules.

- [x] **T-006 (FR-001, FR-002, FR-003): Comment the other files in src/app**

  Give every other source file in `src/app/` the header, and check its comments against the rules.

- [x] **T-007 (FR-001, FR-002, FR-003): Comment the files in test**

  Give every source file in `test/` the header, and check its comments against the rules.

- [x] **T-008 (FR-004): Check the headers in the tests**

  Add a test that fails, with the names of the files, when a source file in `src/`, `bin/` or `test/` doesn't start with the copyright and license lines.
