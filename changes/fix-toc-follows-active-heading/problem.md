# Table of contents doesn't follow the marked heading

## Problem
When the table of contents of an article is taller than its box beside the article, a reader who scrolls down the article sees the marked entry move below the bottom of the box and out of sight. The box stays where it is, so the reader has to scroll the table of contents by hand to see which heading they are at.

## Steps to Reproduce
mordoc 2.2.0 (the table of contents code on main is the same as in the `v2.2.0` tag), the components example site built with `npm --prefix examples/components run build` and served with `test/e2e/serve.ts`, Chromium through Playwright, a window 1400 pixels wide and 380 pixels tall.

1. Open `/guide/code`. The table of contents box spans from y=108 to y=380, and its entries are 350 pixels tall, more than the box's 272 pixels.
2. Scroll the article down in steps of 400 pixels, and after each step read the marked entry's place and the box's `scrollTop`.
- **What happens:** At 1600 pixels, the marked entry "With variables" spans y=368 to y=397, partly below the box. At 2000 pixels, the marked entry "Shown as written" spans y=397 to y=426, wholly below the box. The box's `scrollTop` stays 0 at every step.
- **What should happen:** The box scrolls so that the marked entry stays wholly inside it, at every step.

## Cause
- In `src/app/layout/toc/Toc.tsx`, the `IntersectionObserver` callback only calls `setActiveId`, which moves the marking to another entry. No code scrolls the box that holds the table of contents. That box is `.tocArea` in `src/app/components/Content.module.css`: it sticks below the header, is at most as tall as the window below the header (`max-height: calc(100svh - var(--header-height))`), and scrolls on its own (`overflow-y: auto`). So when the entries are taller than the box, the marking moves to entries the box doesn't show, and `scrollTop` stays 0.
- This explains why the problem appears only on long tables of contents or short windows: when every entry fits in the box, every marked entry is in sight without scrolling.

## Severity and Priority
- **Severity:** Medium: on an article with many headings, or in a short window, readers lose sight of where they are in the article. The article itself and the links still work.
- **Priority:** In the next release, because long reference pages are the ones where readers rely on the table of contents most.
