# Steel Trap v10.17 — build log

Built from `build-v10.16/steel-trap.html`. Single file, offline, same
`steeltrap_*` storage keys, all features retained. Not pushed to GitHub.
Size: 996,449 B (v10.16: 997,380 B).

## Patrick's direction (2026-12-30)

> "GET RID OF UGLY BAR AND MAKE IT THE SAME AS INTERFERENCE IN LOOK FOR
> HOW I ADJUST IT"

## Standing design rules (Patrick, 2026-12-30)

1. **NO UGLY BARS MOVING FORWARD** — no tick/segment/progress-style bars
   in the UI. Clean Brain Workshop rows only, interference-style
   adjustment.
2. **NO CROWDING OF WORDS EVER** — generous spacing/breathing room
   everywhere, nothing crowded.

## What changed

- **Tick/segment bar removed everywhere.** The `██▌░░░` bar appended to
  similarity/complexity values in the paged settings (I / S / E pages)
  is gone, and the matching bar in the Full Setup −0.5/+0.5 steppers is
  gone. `levelTickBar` / `stLevelTickBar` / stepper `tickBar` deleted;
  no bar glyphs remain in the file or the rendered DOM.
- **Similarity/complexity now look and adjust exactly like interference.**
  Paged rows are the same clean monospace row as
  `Classic interference rate : 87.5%` — plain label, colon, plain bold
  value: `Image similarity : 2.5/10`. Click/Space/Right = +0.5,
  Left = −0.5, clamped 0.5–10, no wrap (unchanged behavior, now with
  the interference look).
- **Labels cleaned to match interference rows:** dropped the
  `(0.5-10, half steps)` parenthetical from Image/Channel 1–6/Emotional
  complexity & similarity rows. The half-step explanation stays in the
  page notes.
- **No-crowding audit:** paged rows already carry the generous spacing
  system (line-height 1.95, colon padding 16px, value min-width 132px,
  head margin-top 32px); removing the bar and parenthetical shortens
  every sim/cx row substantially. Full Setup stepper breathing room
  increased: gap 4px→10px, margin-left 6px→14px, button padding
  1px 7px→3px 11px, value min-width 54px centered. No other crowding
  found on the I / S / E / Interference pages.

## Validation

- `node --check` clean on all 6 script blocks; zero external refs.
- jsdom **18/18, zero page errors**: no bar glyphs in DOM, no
  `.st1015-ticks` elements, Full Setup stepper values plain `x.x/10`,
  I page rows render `Image complexity : 2.0/10` /
  `Image similarity : 2.0/10`, click +0.5, Left −0.5, clamp at
  `10.0/10` with no wrap, Interference page `Classic interference
  rate : 87.5%` (same row look), Sounds channels and Emotional rows
  plain `x.x/10` with no bar/parenthetical.

## Partial

- Rendered look in light/dark is Patrick's play-test call.
