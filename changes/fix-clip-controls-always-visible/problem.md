# Clip controls always visible

## Problem
While a clip plays, its round pause button stays in the middle of the video, even when the reader's mouse is not over the clip. The button covers the middle of the video for every reader on every page with a clip.

## Steps to Reproduce
Mordoc 2.2.0, the latest release. Seen on `main` (commit 12e9080), whose clip code is the same as in the tag `v2.2.0`. The components example site served from `examples/components/dist`, Chromium (Playwright 1.65.1), Windows 11, a window 1280 × 900 pixels.

1. Open the page `/media/video/`.
2. Click the Play button on the clip "The volcano".
3. Move the mouse off the clip, to the top left corner of the window.
4. Wait 3 seconds.
- **What happens:** The clip plays, and its pause button stays visible in the middle of the video at full opacity (computed opacity 1, 48 × 48 pixels), covering the lava flow.
- **What should happen:** While the clip plays, the pause button hides about 2 seconds after the mouse stops moving over the clip, and right away when the mouse leaves the clip, as on YouTube. It shows again when the mouse moves over the clip. While the clip is paused, the play button always shows.

## Cause
- `src/app/components/clip/Clip.module.css`: `.toggleMask` and `.toggle` have no rule that hides them, so the button always shows. The comment above them says this is on purpose, so that touch screens, which have no hover, can always reach the button.
- `src/app/components/clip/Clip.tsx`: the component tracks only whether the clip plays (`isPlaying`). It does not track mouse movement or the mouse leaving the clip, so nothing can tell the button when to hide. Together, these explain the symptom: the button shows at full opacity while the clip plays, whether the mouse is over the clip or not.

## Severity and Priority
- **Severity:** Medium: every reader who plays a clip sees its middle covered by the pause button for as long as it plays. The clip still works, and the reader can still pause it.
- **Priority:** Before the next release, because clips show product steps, and the button covers the middle of the video, where those steps usually happen.
