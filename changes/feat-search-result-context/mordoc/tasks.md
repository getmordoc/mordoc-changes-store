# Search results that show where a match is: Tasks

**Change:** `feat-search-result-context`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002): Link a result to the part of the page that matched**

  Pick the part of the page that each search result links to and shows: the top of the page when Pagefind reports a match in the title, otherwise the best section, and the top of the page when no section matched. A result for the top of the page links to the page without `#`, shows no section line, and shows the excerpt of the top of the page.

- [x] **T-002 (FR-001, FR-002): Test which part of the page a result links to**

  Add the page "Search titles" to the components example site, and test in the browser the title match, the section match, the match only before the first heading, and the existing search for an API field, as `qa.md` says for AC-001 and AC-003.

- [x] **T-003 (FR-003): Find the breadcrumb of any page**

  Let the breadcrumb code find the trail of any page by its URL, and say when the page isn't in the side navigation. The breadcrumb above the title of a page uses the same code, and doesn't change.

- [x] **T-004 (FR-003): Show the navigation path of each result**

  Show above each search result's title the labels of its page's breadcrumb, without "Home" and without the page itself, separated by " › ", on one line cut with "…". A screen reader reads the path after the title. The home page shows the path "Home"; any other page that isn't in the side navigation shows no path.

- [x] **T-005 (FR-003): Test the navigation path of the results**

  Test in the browser the path of an article and of an API page, the path "Home" for the landing page, the order of title and path for screen readers, and that the breadcrumb above a page's title hasn't changed, as `qa.md` says for AC-002.
