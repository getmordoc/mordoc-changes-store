# Search results that show where a match is

## Description
As a reader who searches the docs, I want each search result to show where its page sits in the navigation and to link to the part of the page that matched, also when the match is in the page title, so that I can choose the right result without opening several pages.

## Why
- The search window never treats the page title as the part of a page that matched. Take a page whose title is the search word, and which has a section further down whose heading also contains that word. Its search result links to that section and shows the section's text, so the reader lands in the middle of the page instead of at its top.
- A search result shows the page title, and under it at most the heading of one section. It doesn't show where the page sits in the navigation. Pages with the same title in different parts of the site, such as two pages called "Overview" under different groups, look the same in the results.
- A page without headings below its title shows only its title and an excerpt, so the reader can't tell which part of the site it belongs to.
- Readers find the right page faster when each result shows the groups of the navigation that lead to its page.

## What
- A match in the page title, or in the text before the first heading, can be the part of a page that a search result links to and shows.
- Each search result shows the page's path in the side navigation, which the browser looks up from the site's navigation data by the page URL.
- The order of the search results stays as Pagefind ranks it.
