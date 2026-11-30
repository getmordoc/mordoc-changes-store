# Prepare the links of the API pages

## Description
As an author of an API reference, I want links in API texts and links to API pages to be lowercase and checked like every other link, so that every link on my site leads to a page.

## Why
- Since feat-prepare-content-links, pages get a lowercase path. Links in the API texts aren't changed or checked yet, so a link such as `/Guide` there leads nowhere, without an error. The API texts are the descriptions in the spec and the files in `api/enrichment/`.
- Links to API pages aren't checked. After someone renames an operation in the spec, a link to its old page leads nowhere.
- API pages can have capitals in their path: an id `Shop` gives `/api/Shop/create-payment`, while every other page is lowercase.
- Mordoc doesn't check the names that make the path of an API page. An `operationId` such as `支払い作成` gives an empty path, `größe` loses letters, and a route prefix such as `/my api` puts a space in the URL.
- The navigation is checked twice, in two places and with different messages. The API step checks links under an API's route prefix, and the content links check covers all other links.

## What
- API pages get a lowercase path, including the id, the route prefix and the language: `/pt-br/api/shop/create-payment`.
- The author gets an error for an API id, route prefix or `operationId` that doesn't make a working path.
- Links in API texts are prepared like links on pages. They become lowercase, and the author gets an error for a link that leads to no page.
- Links to API pages become lowercase and are checked, wherever they are: on pages, in the navigation, header and footer, and in API texts.
- One check covers all navigation links. The API step only turns `operation:` into the path of its page.
