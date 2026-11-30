# Prepare the links of the API pages: Tasks

**Change:** `feat-prepare-api-links`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-007): Prepare the API files**

  Right after the content files, check the id, route prefix and `operationId`s, load the specs, collect their operations once, and give each API page its path in lowercase, also the language. Build the API pages from what is prepared.

- [x] **T-002 (FR-001, FR-007): Test the paths of the API pages and their names**

  Check the lowercase paths of the API pages in the site `links`, the route prefix in a unit test, and the errors for the names in the site `api-names`.

- [x] **T-003 (FR-003, FR-005): Check links to API pages**

  Add the paths of the API pages to the paths that a link can lead to, and remove the exception for links under the route prefix of an API and the check of those links in the navigation.

- [x] **T-004 (FR-003, FR-005): Test the links to API pages**

  Check links to API pages in any letter case, a link to an API page that doesn't exist on a page and in the navigation, and that the navigation gives one error.

- [x] **T-005 (FR-002, FR-004, FR-006): Prepare the links in the API texts**

  Prepare and check the links in the enrichment files and in the descriptions in the spec files, and validate each description in a spec file, with the spec file and the place of the description in its errors.

- [x] **T-006 (FR-002, FR-004, FR-006): Test the links in the API texts**

  Check the lowercase links in an enrichment file and a spec description in the site `links`, and their errors in the site `errors`, in the build and the preview.
