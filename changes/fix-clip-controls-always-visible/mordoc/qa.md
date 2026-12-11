# Clip controls always visible: QA Plan

**Change:** `fix-clip-controls-always-visible`
**Tasks:** [tasks.md](./tasks.md)

## Test Strategy
- Browser tests in `test/e2e/components.spec.ts`, on the clip "The volcano" on the page `/media/video/` of the built components example site.
- The tests use Playwright's fake clock: each test calls `page.clock.install()` before it opens the page, and moves the page's timers ahead with `page.clock.runFor()`, so no test waits 2 real seconds. The fake clock doesn't change how the video plays.
- "Hidden" means: the pause button's computed `opacity` is `0`. "Shows" means: it is `1`. Each test checks it with `toHaveCSS`, which retries while the 150 ms fade runs.
- The tests of AC-001 and AC-002 fail without the fix: before the fix is built, run them against the code of `main`, and record that they fail.
- The existing clip tests in `components.spec.ts` keep passing: the clip shows its Play button, plays when clicked and pauses when its Pause button is clicked. The accessibility tests in `accessibility.spec.ts` keep passing.
- Commands: `npm test`, which runs `npm run check`, the build tests and the browser tests.
- Manual check, in Chrome and Firefox, on `npm --prefix examples/components run build` served with `node test/e2e/serve.ts examples/components/dist 4599`: play the clip, and watch that the button fades smoothly, and that 2 seconds feels right.

## Test Coverage
- **AC-001:** Following the steps to reproduce:
  - Play the clip, and move the mouse to the top left corner of the page, off the clip: the pause button is hidden right away, without the clock moving.
  - Play the clip, and leave the mouse over the clip: after `runFor(1900)`, the button shows; after `runFor(100)` more, it is hidden.
- **AC-002:** Mouse movement while the clip plays:
  - Play the clip, let the button hide, and move the mouse over the clip: the button shows.
  - Play the clip, `runFor(1500)`, move the mouse over the clip, and `runFor(1900)`: the button still shows, because moving the mouse started the 2 seconds again. After `runFor(100)` more, it is hidden.
  - Play the clip, and rest the mouse on the pause button: after `runFor(3000)`, the button shows.
- **AC-003:** A paused clip:
  - Open the page: the play button shows.
  - Play the clip, let the button hide, then pause it by clicking the video: the play button shows, and after `runFor(3000)` it still shows.
- **AC-004:** Keyboard focus:
  - Play the clip, move the mouse off it so the button hides, take the focus off the button, press Shift and focus the button: the button shows. After a key press, the browser shows the next focus as keyboard focus, as when the reader tabs to the button; pressing Tab until the button has focus would pass through the video embeds' frames on the same page, and take too long. Press Enter: the clip pauses.
  - Click the Play button with the mouse, and move the mouse off the clip without moving it over the button again: the button is hidden, although it has focus from the click.
- **AC-005:** Pausing a hidden button's clip, as a tap does on a touch screen:
  - Play the clip, and let the button hide. Click the video 20 pixels from its top left corner, away from the hidden button, which a click on the middle would hit: the clip pauses, and the play button shows.
