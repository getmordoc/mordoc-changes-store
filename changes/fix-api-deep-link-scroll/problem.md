# Deep links to nested API fields land at the top of the page

## Problem
On an API reference operation page, a link to a nested request or response field often opens the page at the top instead of scrolling to that field. This happens to every reader who opens such a link from a guide page, from a shared URL or from a search result. It happens at any nesting depth, and only some attempts work.

## Steps to Reproduce
mordoc 2.2.0, Microsoft Edge or Google Chrome on a desktop. You need a site with an API reference whose OpenAPI spec has an operation with nested request body fields. These steps use an operation **Create order** at `/orders/create-order`, whose request body has an object `customer` with a field `email`, and an object `customer.address` with a field `city`. Use any operation of your own with the same shape, and its own field names.

Build the site with `mordoc build`, and serve its `dist` folder, or deploy it. Search only works in a built site. The problem doesn't happen every time, so repeat each case a few times. Use a new private window for each attempt, so that no files are cached.

Opening a link in a new tab:

1. Open a new private window.
2. Paste `<site>/orders/create-order#customer.address.city` into the address bar, and press Enter. `city` is two levels down, under **customer** › **address**.
3. Close the window, and repeat steps 1–2 three more times.
4. Repeat steps 1–3 with `<site>/orders/create-order#customer.email`. `email` is one level down, under **customer**.
- **What happens:**
  - Most attempts open the page at the top, showing the title **Create order**. Scroll down and you find **customer** › **address**, or **customer**, already expanded, with the field visible inside it. The page just didn't scroll there.
  - Some attempts do scroll to the field. When we tested, a two-level link and a one-level link each reached their field in 1 of 4 attempts.
  - Pressing F5 on a page that stayed at the top sometimes scrolls to the field, and sometimes doesn't.
- **What should happen:** Each time, the page opens with the field at the top of the content area, below the header.

From search:

1. Open a new private window, and go to the site's home page.
2. Press Ctrl+K, and type `city`.
3. Click the result that leads to **Create order**, `/orders/create-order#customer.address.city`.
4. Close the window, and repeat steps 1–3 three more times.
- **What happens:** Most attempts open **Create order** at the top, with **customer** › **address** expanded further down the page. When we tested, 1 of 4 attempts scrolled to the field.
- **What should happen:** Each time, the operation page opens with the field at the top of the content area, below the header.

## Cause
- `Field` in `src/app/openapi/FieldTree.tsx` renders every nested field, but puts its children in a `<field>-children` wrapper with the `hidden` attribute until the parent is in the `expanded` set. A nested field is in the HTML, but has no position until all its parents are expanded. So the browser's own scrolling to the `#` target can't reach it.
- The deep-link effect in `Operation` (`src/app/openapi/Operation.tsx`, lines 88–104) runs when the hash changes. It calls `setExpanded` to add the field's parents, then calls `scrollIntoView` on the field one `requestAnimationFrame` later. It assumes that React has rendered the expanded parents by then, but React doesn't guarantee that. A state update made in an effect may be rendered in a later task, after that frame. When the frame comes first, the field is still inside a hidden wrapper, so `scrollIntoView` does nothing. Nothing tries to scroll again after React expands the parents. So the page stays where it was, with the field expanded but out of view.
- We confirmed this by logging every `scrollIntoView` call while following the steps above on a built site with this shape. In every attempt that stayed at the top, the call on the field happened while its parents' wrappers still had the `hidden` attribute. In the example, those are `customer-children` and `customer.address-children` for `customer.address.city`. In every attempt that worked, no parent was hidden at that moment.
- How this explains each symptom:
  - **Only some attempts work:** the outcome depends on which comes first, the frame or React's render. Load timing decides that, so it varies from run to run.
  - **Any depth:** one `setExpanded` call adds all parents at once, so one level and two levels race the same way.
  - **A reload sometimes works:** a reload loads cached files, about 130 ms instead of 465 ms to the first scroll, which changes which comes first. `src/app/main.tsx` clears React Router's saved scroll positions on reload, so the reload doesn't restore an old scroll position.
  - **Search:** clicking a result navigates inside the app (`SearchModal.tsx`, line 185), which changes the hash and runs the same effect. Before that, React Router's `<ScrollRestoration>` in `src/app/App.tsx` looks for the hash target. It finds the field still hidden, so its `scrollIntoView` does nothing, and it scrolls the page to the top. Then the `Operation` effect scrolls one frame later, and races as above. The log showed these two calls on the field in every search attempt.

## Severity and Priority
- **Severity:** Medium: a reader who follows a link to a nested field usually sees the top of a long operation page, and has to find the field by hand. On an operation with many fields, the field can be several screens down. No content is lost.
- **Priority:** Before the next release, because guide pages and search both link to nested fields, and most of those links fail.
