# Comment the source files the same way: QA Plan

**Change:** `chore-source-file-comments`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- The header check in `test/build/source-file-headers.test.ts` runs with `npm test`.
- The behavior of Mordoc must not change: all existing build and e2e tests keep passing, and `npm run check` passes.
- The comments are checked in the review of each folder's task, against FR-002 and FR-003.
- Run `npm test`.

## Test Coverage
- **AC-001:** The header check passes for every source file in `src/`, `bin/` and `test/`. In the review, each header's description says what its file is for.
- **AC-002:** In the review, no `//` comment stands directly above a function, class, type or constant: a search for a line comment directly followed by such a declaration finds none.
- **AC-003:** In the review of each folder, every remaining comment matches the code and is short and plain, and every removed comment added nothing to the code. A search finds no comment with a line of dashes or equal signs.
- **AC-004:** Remove the header from one source file: the header check fails and names that file. Put the header back: it passes.
- **AC-005:** `CONTRIBUTING.md` has the section "Comments" with the header and the rules of FR-002 and FR-003.
