# Search results that show where a match is: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`, in the search window (`src/app/layout/header/SearchModal.tsx` and `SearchModal.module.css`) and the breadcrumb (`src/app/layout/breadcrumb/useBreadcrumb.ts`).
- **FR-001:**
  - `SearchModal.tsx` has a constant `TITLE_WEIGHT = 7`: Pagefind's default weight of a match in an `<h1>`. Pagefind gives each match its own entry in `weighted_locations`, with its own `weight`; matches never add up into one entry, so only a match in an `<h1>` has the weight 7.
  - `SearchModal.tsx` has a function `pickSubResult(subResults)` that replaces `bestAnchoredSubResult`, and picks the part of the page that a result links to and shows. Its first rule: when the sub-result without an `anchor` (the top of the page, with the title) has an entry in `weighted_locations` whose `weight` is `TITLE_WEIGHT`, it gives that sub-result. It compares no text, and uses no `balanced_score` for this rule.
  - A result whose picked sub-result has no `anchor` links to the page URL without `#anchor` (`data.url`), has no `sectionTitle`, and shows the `excerpt` of that sub-result.
- **FR-002:**
  - The second rule of `pickSubResult`: when the title has no match, it gives the sub-result with an `anchor` whose `balanced_score`s add up to the most, as `bestAnchoredSubResult` does now.
  - The third rule of `pickSubResult`: when no sub-result with an `anchor` matched, it gives the sub-result without an `anchor`, and the result is built as for FR-001.
  - When Pagefind gives no sub-results, the result links to `data.url` with `data.excerpt` and no `sectionTitle`, as now.
- **FR-003:**
  - `useBreadcrumb.ts` has a function `breadcrumbFor(pathname)`, built from the code of `useBreadcrumbEntries`, that gives `{ entries, inNavigation }` for any page: `entries` is the trail that `useBreadcrumbEntries` gives now for that page, and `inNavigation` says whether the page itself was found in the side navigation.
  - `useBreadcrumb.ts` has a hook `useBreadcrumbFor()` that gives `breadcrumbFor` with the site's navigation, languages and translations.
  - `useBreadcrumbEntries` uses `breadcrumbFor` for the current page, and gives the same entries as now.
  - The search window works out each result's `navPath: string[]` when it draws the result, not when it searches, so the search needs no access to the navigation: the labels of `entries` without "Home" and without the page itself when `inNavigation` is true, or an empty list when it is false. For the home page of a language, whose URL is the language's prefix or `/`, `navPath` is the first entry of `entries` alone, "Home" in that language.
  - Each result in the search window has a `resultPath` element after the title, with the labels joined by " › ", only when `navPath` isn't empty.
  - `SearchModal.module.css` has a `.resultPath` style: small, muted, one line, cut with "…", and `order: -1`, so it shows above the title.
- **Tests:**
  - The components example site (`examples/components`) has a page whose title and a section heading below it contain the same word, in a group of the side navigation.
  - `test/e2e/search.spec.ts` has the browser tests of AC-001 to AC-003.

## Decisions
- **D-001:** A match in the title is a match of the sub-result without an anchor with the weight 7, because Pagefind gives that weight only to an `<h1>`, and the only `<h1>` without an `id` on an article or API page is its title. A `#` heading in a page's Markdown is an `<h1>` with an `id`, so it starts an anchored sub-result of its own; on the landing page, the `<h1>` of the hero comes before every heading with an `id`, and is the page's title. A built test page showed that the browser gets the weight as exactly `7`. Rejected: comparing the search words with the title in our code, which repeats Pagefind's matching and can disagree with it; taking the sub-result with the highest score, which lets a section beat a title match.
- **D-002:** The path is looked up in the browser with the breadcrumb's own code, because the spec says the two never differ. Rejected: writing the path into the index with `data-pagefind-meta`, which the spec rules out, and a second lookup of the navigation in the search window, which can drift from the breadcrumb.
- **D-003:** The path comes after the title in the HTML and is moved above it with CSS `order: -1`, because a screen reader reads a result in HTML order, and NFR-001 wants the title first. Rejected: the path first in the HTML, which a screen reader reads before the title.
- **D-004:** The excerpt of a title match is the excerpt of the sub-result without an anchor, not of the whole page, because that sub-result is the text at the start of the page and has the matches highlighted.
