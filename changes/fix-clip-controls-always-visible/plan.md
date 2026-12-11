# Clip controls always visible: Technical Plan

**Problem:** [problem.md](./problem.md)
**Specification:** [spec.md](./spec.md)

## Approach
- Built in `mordoc`, in `src/app/components/clip/Clip.tsx` and `src/app/components/clip/Clip.module.css`, with tests in `test/e2e/components.spec.ts`.
- `Clip.tsx` has a state `isIdle`: true while the clip plays and the mouse has not moved over the clip for 2 seconds, or has left it. `Clip.tsx` sets `data-idle` on the `.wrap` element while `isIdle` is true.
- `Clip.module.css` hides the button with `opacity: 0` on `.toggle` only under `.wrap[data-idle]`, through the `opacity` transition that `.toggle` already has (150 ms).
- **FR-001:**
  - `Clip.tsx` sets `isIdle` to false when the clip pauses, and clears the 2-second timer.
- **FR-002:**
  - `Clip.tsx` has a constant `IDLE_DELAY_MS = 2000`.
  - `Clip.tsx` starts the timer when the clip starts playing, and sets `isIdle` to true when it runs out.
  - The `onMouseLeave` handler of `.wrap` sets `isIdle` to true while the clip plays, and clears the timer.
  - `Clip.tsx` clears the timer when React unmounts the clip, such as when the reader follows a link to another page within 2 seconds of moving the mouse.
- **FR-003:**
  - The `onMouseMove` handler of `.wrap` sets `isIdle` to false and starts the timer again while the clip plays.
  - The rule that hides `.toggle` excludes `.toggle:hover`.
- **FR-004:**
  - The rule that hides `.toggle` excludes `.toggle:focus-visible`.
- **FR-005:**
  - The `onClick` of the `<video>` stays as in 2.2.0.
- **NFR-001:**
  - The button is hidden only with `opacity`, never with `display`, `visibility` or `aria-hidden`.
- The comment above `.toggleMask` in `Clip.module.css` says when the button hides, instead of "It always shows".

## Decisions
- **D-001:** Hide the button with `opacity: 0`, because it stays in the tab order, keeps its accessible name and stays clickable (NFR-001, FR-005). Rejected: `visibility: hidden` and `display: none`, which take the button out of the tab order.
- **D-002:** Handle hover and keyboard focus in CSS with `:hover` and `:focus-visible`, because the browser already knows both, and `:focus-visible` already ignores focus from a mouse click (FR-004). Rejected: tracking hover and focus in React state, which repeats what the browser does.
- **D-003:** Track only mouse movement and the 2-second timer in React, in `Clip.tsx`, because CSS can't tell when the mouse stopped moving. Rejected: a CSS-only `:hover` rule, which keeps the button showing while the mouse rests anywhere over the clip.
- **D-004:** Put `opacity: 0` on `.toggle`, not on `.toggleMask`, because `.toggle` is the element that has `:hover` and `:focus-visible` and already has the `opacity` transition.
- **D-005:** No extra code for touch screens, because a tap on a playing clip pauses it (FR-005), and a paused clip shows its button (FR-001).
