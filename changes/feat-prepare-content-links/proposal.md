# Prepare content links

## Description
As a documentation author, I want Mordoc to check every link to a page when it builds, so that readers never follow a link that leads nowhere.

## Why
- Mordoc is built for lowercase URLs, but today a page keeps the letter case of its file name, such as `/Guide` for `Guide.md`. So one page has an address that readers and authors have to write in exactly the right letter case.
- A link to a page that doesn't exist, such as after a page was renamed, is built without a warning. Readers find it, instead of the author.
- Links to pages are in many places: the text of pages, buttons, the navigation, the header, the footer and the API pages. Today only the navigation is checked, and only on a site with API pages.

## What
- Every page gets its path in lowercase, so readers never have to guess the letter case.
- Mordoc makes every link to a page lowercase, so authors can write it in any letter case.
- Mordoc checks that every link to a page leads to a page that exists, wherever the link is.
- Authors see links that lead nowhere when they build and in the preview.
