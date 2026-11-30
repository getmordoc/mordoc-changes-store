# Check duplicate paths: Tasks

**Change:** `feat-check-duplicate-paths`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-003): Rename the steps that make pages**

  Call the step that makes content pages `prepareContentPages` and the step that makes API pages `prepareApiPages`, give each content page the name of its file as the author sees it, and let the API step give its API pages with their path, language, spec file and `operationId`.

- [x] **T-002 (FR-001, FR-002): Find duplicate paths**

  Find each path that two or more content pages, API pages or files in `public` claim, with letter case ignored, leaving out paths that only copies in other languages claim, with the sorted names of everything that claims it.

- [x] **T-003 (FR-001, FR-002): Test finding duplicate paths**

  Check each kind of duplicate, the `index.html` of a folder, letter case, a page and a folder with the same name, copies in other languages, and the sorted names.

- [x] **T-004 (FR-002, FR-003, FR-004): Check duplicate paths in the build**

  After the content pages and API pages are made, add an error for each duplicate path to the report and leave out the pages that claim it and their copies, and remove the duplicate checks of the content pages and of the API pages.

- [x] **T-005 (FR-002, FR-003, FR-004): Test the duplicate paths in the build**

  Check the errors and the built pages in the site `duplicate-paths`, and the new error for the duplicate pages in the site `errors`, in the build and the preview.
