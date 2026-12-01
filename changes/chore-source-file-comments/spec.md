# Comment the source files the same way: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** A contributor who opens any source file of Mordoc sees at its top what the file is for, its copyright and its license.
- **AC-002:** A contributor who hovers over a function, class, type or constant with a comment sees that comment in their editor.
- **AC-003:** A contributor finds no comment that says something other than what the code does, and every comment is short and plain.
- **AC-004:** A contributor who adds a source file without a header sees the tests fail, with the name of that file.
- **AC-005:** A contributor or agent can read the rules for comments in the repository.

## Functional Requirements

### FR-001: The header of a source file
Every source file of Mordoc starts with a header. The header says in one or two sentences what the file is for, followed by the copyright, where the authors are listed, the license and where the license text is.

- The source files are the TypeScript, JavaScript and CSS files in `src/`, `bin/` and `test/`. The files of the test sites in `test/`, such as pages and settings, are not source files.
- The copyright is "Copyright (c) 2026 The Mordoc Authors", the same as in the LICENSE file. The header points to the LICENSE file, which has the license text and the copyright, and to the AUTHORS file, which lists the authors.
- The license is named with the standard line `SPDX-License-Identifier: MIT`.
- The header is a plain comment, not a documentation comment, so editors never show it as the documentation of the code below it.

### FR-002: Comments on functions, classes, types and constants
A comment that explains a function, class, type or constant is a documentation comment (`/** */`) directly above it.

- A function, class, type or constant without a comment stays without one.
- A comment inside the code, about a line or a block, stays a line comment (`//`).

### FR-003: Checking the existing comments
Every existing comment in the source files is checked against the code.

- A comment that says something the code doesn't do, or names a file, function, option or behavior that no longer exists, is corrected.
- A comment that adds nothing to the code is removed. A comment adds nothing when it only says what the code itself shows, such as `// Leaf item — path only, no children` above `if (item.path && !item.children)`.
- A comment that explains why the code is the way it is, or something a reader can't see in the code, stays.
- A comment that stays but is long or hard to read is rewritten in short, plain sentences that say the same, and in the same layout as the other comments.
- A section of a file is marked with a plain comment with its title, such as `/* Body */`, without lines of dashes or equal signs around it.
- A comment that only names a class of a CSS framework Mordoc doesn't use, such as `/* gap-3 */`, is removed.

### FR-004: The check for headers
The tests fail when a source file doesn't start with the copyright and license lines of FR-001, and name each such file.

### FR-005: The rules for comments
The rules of FR-001, FR-002 and FR-003 are written down in the repository, for contributors and agents.

## Non-Functional Requirements

None

## Boundaries
- The behavior of Mordoc stays the same: only comments change.

## Constraints
- None

## Risks
- Checking every comment is judgment work, so the review of the pull request takes longer than for a change in code.

## Open Issues
- None
