# Check duplicate paths

## Description
As a site author, I want an error when two things on my site get the same path, so that every page and file I make can be reached.

## Why
- When two things claim one path, only one of them can be served, and the reader never sees the other one.
- Mordoc checks duplicates in two places, in two forms: pages with pages, per language, in the content step, and API pages with pages, at the very end, as "API reference build failed".
- A page and a file in `public` with the same path aren't checked at all, such as `content/en/guide.md` and a file `public/guide` or `public/guide/index.html`. Both are written to the same place when the site is built.

## What
- One check finds every path that is claimed twice, by content pages, API pages and files in `public`, in every language, with letter case ignored.
- The author sees one error per duplicate path, naming everything that claims it.
- None of the duplicates becomes a page, so links to them are reported as leading to no page.
- The check runs after all paths are made and before any link is checked.
