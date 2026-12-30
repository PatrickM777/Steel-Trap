# Steel Trap v9.1 — Build Log (urgent screen-mixing fix)

Base: build-v9/steel-trap.html (653,269 B)
Output: build-v9.1/steel-trap.html (**657,542 B**), single file, offline.
Not pushed to GitHub. Same steeltrap_* keys; all v9 features retained.

## The bug Patrick reported
"This is horrible. The setup page is mixed with the game page."

## Root cause (reproduced in jsdom before fixing)
v9 was a CSS/JS layer over v8.1 that hid the old Play-screen setup
elements one by one (quick bar, HUD, config grid, preset bar, nav).
It missed one: the legacy **Stimulus Library** block ("PICK & WEIGHT
YOUR STIMULI" — every modality's pickers and frequency weights) lives
inside #sec-arena in the DOM and was never hidden. On the Play screen
it rendered as a full setup page flowing under/through the fixed
Brain Workshop chrome (title, shortcut list, stats, blue prompt),
so setup and game were literally mixed on one screen. The legacy
START / End button wrapper divs also remained as visible empty boxes.
Secondary: while a paged settings screen or the Saved Setups overlay
was open, the Play chrome/grid stayed rendered underneath (covered
by the opaque settings screen, but visible around the setups panel).

## Fix
- Stimulus Library tagged `#bw9-stimlib`, `display:none` by default;
  opens as its own clean full screen via **O: Other Screens >
  Stimulus Library (pick & weight)**, with "← Back to Play (Esc)".
  Feature fully retained, just no longer on the Play screen.
- Exactly one screen at a time: opening any paged settings screen,
  the Saved Setups overlay, or the Stimulus Library hides all Play
  chrome (title/keys/stats/prompt/session/thresholds) and the grid;
  closing (Esc / Enter / back) restores the clean Play screen.
  Overlays are mutually exclusive; navigating to any section closes
  them. Full Setup and every other section already replaced the
  arena via switchNav — verified sole-visible for all 11 sections.
- Legacy START/End wrappers hidden; "End & save score" reappears
  in-session only, as plain text under the grid.
- Play screen no longer scrolls (body overflow hidden on arena).
- Action rows in list screens (e.g. Other Screens entries) now
  activate on first click/tap instead of requiring select-then-click.

## Validation
- Reproduction first: jsdom computed-style dump of v9 showed
  Stimulus Library `display:block` on the Play screen alongside the
  grid and chrome; after the fix the only visible arena child is
  the grid container.
- jsdom suite **49/49 passed, zero page errors**, including explicit
  assertions: only grid visible in arena on Play; chrome + arena
  hidden while settings list open (incl. after paging) and restored
  on Esc; same for Saved Setups overlay and Stimulus Library screen;
  exactly one of 11 sections visible at all times; F1/F2, V theme,
  SPACE start -> running (End & save visible, stimlib hidden) ->
  Esc cancel -> chrome restored.
- `node --check` on extracted script: clean.
- Forbidden-claim greps: "g-rating" only as pre-existing internal
  element ids (UI says Session Load Index); no fluke odds.

## Named partials
- No headless browser in this environment; verified via jsdom
  computed display/visibility, not a rendered screenshot.
- v9 partials otherwise carried unchanged.
