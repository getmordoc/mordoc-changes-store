# Validate content pages: Tasks

**Change:** `feat-validate-content-pages`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-002): Find the content files**

  Find every file in each language folder of `content`, without hidden files and files in hidden folders, and make pages of the files that end in `.md`, as before.

- [x] **T-002 (FR-002): Test that hidden files and folders aren't pages**

  Add a hidden page and a page in a hidden folder to the test site, as AC-004 in `qa.md` says, and test that the build reports no problem for them and makes no page of them.

- [x] **T-003 (FR-001, FR-003, FR-004, FR-005): Prepare the content files**

  Check each content file for its extension, its name and the names of its folders, its translation in the default language, and pages with the same path. Add the errors to the list of problems, and make pages only of the files without an error.

- [x] **T-004 (FR-001, FR-003, FR-004): Test the errors in the content files**

  Add the files of AC-001, AC-002 and AC-003 in `qa.md` to the test site, and test that the build reports their errors, and that no page comes from a file with an error.
