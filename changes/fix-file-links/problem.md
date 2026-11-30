# Links to files show "page not found"

## Problem
A reader who clicks a link to a file in `public`, such as an image or a PDF, sees Mordoc's "page not found" screen instead of the file. The file exists: its address opens it when it is typed in the browser or the page is reloaded.

## Steps to Reproduce
Mordoc on `main` (a128251), the built example site `examples/components` with one extra page, served as a static host serves it, Chromium.

1. Add the page `content/en/file-links.md` with `[A link to a file](/images/route-map.jpg)` and `{% button path="/images/route-map.jpg" %}A button to a file{% /button %}`.
2. Build the site with `mordoc build`, and serve `dist` with `node test/e2e/serve.ts dist 4791`.
3. Open `http://localhost:4791/file-links`, and click the link.
4. Open the page again, and click the button.
5. Open `http://localhost:4791/images/route-map.jpg` directly.
- **What happens:** After steps 3 and 4 the address is `/images/route-map.jpg`, but the page shows the heading "Page not found", as HTML. Step 5 gives the image, with status 200 and type `image/jpeg`.
- **What should happen:** Steps 3 and 4 open the image, as step 5 does.

## Cause
- `ContentLink` (`src/app/components/link/ContentLink.tsx`), `Button` and `Card` render every link that starts with a slash as a React Router `<Link>`, and only a link to another website as a normal `<a>`. The navigation, the header and the footer do the same, in `Sidenav.tsx`, `Topnav.tsx`, `HeaderLinks.tsx` and `Footer.tsx`.
- A React Router `<Link>` doesn't ask the server for the address: the app looks for a route itself. The routes in `src/app/routes.tsx` are only the pages, so `/images/route-map.jpg` matches the last route, `*`, which shows `NotFound`. The address changes, but the file is never requested.
- A typed address or a reload asks the server, which has the file, so step 5 works.
- Since feat-prepare-content-links, `prepareContentLink` knows which links lead to a file in `public`, but it only checks them and leaves them as written; nothing tells the components that such a link is a file.

## Severity and Priority
- **Severity:** Medium: on a site that links to files, no reader can open one with a normal click, and sees "page not found" for a file that exists. Most sites link to pages, not files; a reader can reload the page or open the link in a new tab, and an author can use the full address of the file.
- **Priority:** After the 2.2.0 release, in a later release: it was there before 2.2.0, it has ways around it, and 2.2.0 is about paths and links that are checked.
