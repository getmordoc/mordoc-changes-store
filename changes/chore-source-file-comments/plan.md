# Comment the source files the same way: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`.
- The source files are the `.ts`, `.tsx`, `.js` and `.css` files in `src/`, `bin/` and `test/`, without the build output (`dist/`) of the test sites. `src/app/index.html`, `src/app/tsconfig.json`, the font files and the pages and settings of the test sites have no header.
- Every source file starts with this header, in a `/* */` comment, with the file's own description:

  ```
  /*
   * <What the file is for, in one or two sentences.>
   *
   * Copyright (c) 2026 The Mordoc Authors
   * SPDX-License-Identifier: MIT
   * See the LICENSE and AUTHORS files in the root of this repository.
   */
  ```

- **FR-001, FR-002, FR-003:**
  - Every source file in `src/types/` and `bin/` has the header, and its comments follow FR-002 and FR-003.
  - Every source file in `src/core/` has the header, and its comments follow FR-002 and FR-003.
  - Every source file in `src/cli/` has the header, and its comments follow FR-002 and FR-003.
  - Every source file in `src/app/components/` and `src/app/layout/` has the header, and its comments follow FR-002 and FR-003.
  - Every other source file in `src/app/` has the header, and its comments follow FR-002 and FR-003.
  - Every source file in `test/` has the header, and its comments follow FR-002 and FR-003.
- **FR-004:**
  - `test/build/source-file-headers.test.ts` reads every source file in `src/`, `bin/` and `test/`, and fails with the list of files that don't start with a comment that has the copyright line and the SPDX line.
- **FR-005:**
  - `CONTRIBUTING.md` has a section "Comments" with the header, and the rules of FR-002 and FR-003.

## Decisions
- **D-001:** The header is a `/* */` comment, because TypeScript and editors take a `/** */` comment as the documentation of the code below it. Rejected: `/** */` for the header.
- **D-002:** The license is named with `SPDX-License-Identifier: MIT` and a pointer to LICENSE, because tools read that line and the full text stays in one place. Rejected: the full MIT text in every file.
- **D-003:** The check for headers is a test in `test/build/`, because `npm test` runs those tests with Node and needs no extra tool. Rejected: a Biome rule, which Biome doesn't have for file headers.
- **D-004:** The check covers only the copyright and SPDX lines, because whether a description is right is judgment work for the review. Rejected: checking the description too.
- **D-005:** The rules go in a new `CONTRIBUTING.md`, because `AGENTS.md` and `CLAUDE.md` are not committed in this repository, and contributors look for the rules there. Rejected: the README, which is for the people who use Mordoc.
