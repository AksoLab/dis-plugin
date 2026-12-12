# Motion & prototyping in Dis

Motion is a hierarchy tool, not decoration: it says what just appeared, what changed, what's tappable and
where you went. Every animation must answer "what does this explain?" — if nothing, cut it.

## Numbers (defaults; deviate with a reason)

| What | Duration | Easing |
|---|---|---|
| Hover / press feedback, toggles, chips | 120–200ms | ease-out (press can be 80–120) or `spring(400, 30)` |
| Small UI entrances (cards, list rows, toasts) | 200–300ms | ease-out `cubic-bezier(0.2, 0.8, 0.2, 1)` |
| Hero / page entrance (the one moment) | 400–700ms | ease-out; spring `170/26` for objects |
| Exits / dismiss | ~70% of the entrance (150–250ms) | ease-in |
| Screen transitions (push, slide-up sheet) | 300–400ms | built in |
| Ambient loops (float, pulse, marquee) | 2–6s per cycle, marquee 20–40s | linear / ease-in-out |

- Ease-out to come IN (fast start, soft landing), ease-in to go OUT. Never linear for UI entrances; linear only for
  marquees, spinners, scroll scrubs.
- Stagger 40–80ms between siblings (lists, hero lines, cards); cap the total sequence at ~600ms — with > 8 items,
  stagger the first 6 and let the rest arrive together.
- Offsets small: y 12–24px, x 24–32px, scale from 0.95–0.98, blur ≤ 8px. Big travel reads as "slow" and is
  vestibular-unfriendly.
- Springs: stiffness ↑ = faster, damping ↓ = bouncier. 170/26 smooth, 300/20 snappy, 300/15 a touch of overshoot
  (playful brands only). A spring ignores `duration`.

## Choreography

- **One hero moment per screen**: the headline + primary visual get the richest entrance; everything else is quieter
  (shorter, smaller offsets, or none).
- Order = reading order: headline → body → CTA → visual, 60ms apart. Put `stagger` on the parent column
  instead of hand-tuned delays.
- Below the fold: `inView` (plays once as it scrolls in), `fade-up` 400–500ms; group a section's cards under one
  staggered parent rather than animating each card separately.
- Scroll-scrubbed (`scroll` trigger) only for one or two signature moments (a stat counter, a parallax visual); never
  for body text.
- Loops: ≤ 3 visible at once (lint warns), never on text you have to read; marquee logos are the classic OK one.
- Feedback on everything tappable: hover `to:{scale:1.02–1.03}` or a hover/pressed `state` variant; press
  `to:{scale:0.97}` 100ms. Touch devices have no hover — the pressed state must stand on its own.
- Navigation: `push` for drill-down (list → detail), `slide-up` for sheets/modal tasks, `dissolve` for tab switches /
  peer screens, `instant` for tab bars that should feel native-instant.
- Menus / popovers / tooltips: an anchored `overlay` on the trigger (⋯ at a right edge → `align:"end"`, dropdown
  under a field → `"start"`, tooltip → `hover` + `position:"above"`, offset 6–8). Menus ≤ 280 wide, 44pt rows on
  touch, with surface + radius + soft shadow. 2–7 quick actions → menu; long or multi-step → `slide-up` sheet.
  Syntax: `get_guide` → Motion & prototyping.

## Scenes (timelines) — for stories, not decoration

- A scene is a timeline on a frame (`timelines`), clips join it with `start` / `after` (API: get_guide → Timelines &
  scenes). Use it for a product story (comment typed → agent answers → addressed), not for ordinary entrances.
- Author the design as the scene's **rest** pose (what a screenshot without `at` shows); clips describe how it gets
  there. Sequence with `after` links instead of hand-added delays so `retime` keeps the rhythm.
- Rhythm: beats 200–500 ms apart, typing 30–60 chars/s (user) / 60–80 (agent), a 3–5 s hold before a loop, total
  scene ≤ 12 s. Loop with `reset: "fade"`; pause off-screen (default).
- Text: typewriter for conversations, `swap` for rotating headline words (hold ≥ 1.8 s), `count` for stats once in
  view. Never type body copy people must read to use the page.
- Layout growth (a reply arriving) = `collapse` + parent `layoutTransition`, never a jump. Rows that leave (a
  "Working…" line) = `hide` + `collapse: true` (or `collapse: "exit"` on a fade-out clip): siblings slide up, no gap.
- Sticky bars react to the page, not themselves: give the bar's timeline `source` (the hero CTA) + `trigger:
  "scrollPast"`; check with `screenshot {scrollY}` before/after the source passes.
- Depth on scroll / hover: `shadowBlur` / `shadowY` (+ `padding` for a tightening bar) keyframes, 160–240 ms.
- Cursors: stagger first picks with focus `delay` (2.6 s / 4.2 s) so two followers never move together.
- Variant changes in a scene use `setVariant` with `morph` (badges, pins, chips morph instead of swapping).
- Carousels: `carousel` on the row frame (content once, it repeats virtually), pause on hover; cursors use `follow`
  on a focus line, `lag` 0.04–0.08 reads as a hand. Keep `wander` radius ≤ 40 px.
- Trigger: `inView` (threshold 0.3–0.5) for below-fold stories, `load` for the hero; `manual` + a Replay control
  (`on:[{event:"tap", action:"restart", to:"<timeline id>"}]`) when the user should start it. `play` / `pause` work
  the same way.
- Compact header on scroll: a clip with `trigger:"scrollPast"` (`source` = the hero, `offset` px) on the nav —
  reverses when scrolled back.
- After big timing edits use the `retime` op (`scale` / `shift` + `after`) rather than rewriting starts by hand.
- Check with `get_motion {id}` (schedule) and `screenshot {id, times:[…]}` (filmstrip at key beats). Tell the user
  they can scrub it in the timeline panel (⌥T) or the Preview scrubber.

## Frequency rule
- How often will someone see it? 100+/day (list hover, typing, tab switches, keyboard shortcuts, command palette)
  → no animation or ≤ 120ms opacity only. Occasional (opening a panel, a toast) → standard 200–300ms. Rare
  (onboarding, a launch hero, a success moment) → this is where richer motion belongs.
- Keyboard-initiated actions never wait on animation.

## Scroll structure (preview)

- Sticky nav: a DIRECT child of the screen frame (inside the hero it only sticks while the hero is on screen), with
  a background (or blur) so content doesn't show through.
- Mobile tab bars / FABs: `position:"fixed"` + `absolute:true` + `bottom:0` anchors; add bottom padding (bar height
  + safe area) to the screen so the last row isn't hidden (lint `fixed-overlap`).
- Carousels: `overflow:"scroll"` row + `scrollSnap:"start"` (or `center`), padding = page margin.

## Accessibility (reduced motion)

- Preview's Reduce motion (and the OS setting) shows every entrance in its final state and makes hover/press
  instant — design so the final state is complete on its own (nothing important only visible mid-animation).
- Prefer fades and small offsets; avoid big x/y travel, spins, zooms > 0.5 and blur-only reveals (lint
  `motion-reduced`). No flashing > 3 per second.
- Don't hide content behind hover-only interactions on touch platforms.

## Verify (part of the critique loop)

1. `screenshot {id, scrollY:0, times:[0,100,200,350,600]}` → filmstrip of the opening: does the hero land in order,
   is anything invisible too long, does the final frame equal the static design?
2. `screenshot {id, scrollY:<section top - 300>, times:[0,200,500]}` for each below-fold section: in-view reveals,
   sticky nav present and readable over the content, fixed bars not covering content.
3. `screenshot {id:"<button>", state:"hover"}` / `"pressed"` → states visible and distinct.
4. `lint {id}` → fix `motion-*` / `fixed-overlap` warnings.
5. `preview {id}` so the user can feel it (phone ≤500px wide, browser otherwise).
6. Handing the scene to code: `export_motion {id, format:"md"}` to check the time table reads right, then
   `export_motion {id, format:"bundle", path:"<folder>"}` writes motion.json + dis-motion.js + CSS + React hook
   (relative = next to the doc; or inside your workspace / ~/Downloads) — don't request the bundle inline (~170 KB).
   The user can also export it from Code › Motion. Don't hand-write timing for code.
