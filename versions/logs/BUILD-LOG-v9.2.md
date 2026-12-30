# Steel Trap v9.2 — Build Log

Built from `build-v9.1/steel-trap.html` (657,542 B) → `build-v9.2/steel-trap.html`
(**668,549 B**), single self-contained file, offline, same `steeltrap_*` keys,
all features retained, light/dark Brain Workshop layout from v9.1.
**Not pushed to GitHub.**

Reference: Patrick's full-resolution Brain Workshop 4.8.4 video
(`media_library/video/38/382ef9…bb99.mp4`, 80 s); frames extracted at 1 fps
and viewed. Plus Patrick's correction that the colored arrow on settings
screens is his mouse cursor, not a game element.

## What changed vs v9.1

1. **Sound sets screen (S)** — retitled "Choose sound sets to Sound n-back
   tasks." Rows in Brain Workshop format: `Use sound set 'letters' for
   channel 1 : Yes/No` for each existing Steel Trap set (letters,
   instruments, nature, my sounds — no fake BW sets invented),
   `Use sound set 'tones' for channel 2`, and ear-assignment rows
   `Channel 1 is : left/both/right`, `Channel 2 is : left/both/right`
   (new `cfg-aud-ear` / `cfg-aud2-ear`, persisted in settings objects,
   last-used, saved setups, backup). Panning via StereoPanner applies to
   synthesized channel-1 sounds (instruments/nature/generated) and
   channel-2 tones. Steel Trap extras (source, complexity, similarity,
   uploads, library) remain as additional rows in the same style.
2. **In-session presentation** — stimulus enlarged to fill most of its cell
   (SVG/img 88%, position square 85%, symbols 12vmin). Flash default now
   1.0 s; stimulus always blanks before the next trial
   (`min(flash, interval×0.9)`). Center-cell "+" crosshair persists through
   the blank period (re-added on clear, no 400 ms poll lag). Bottom match
   labels: one per active modality, evenly spaced, `A: position   F: color
   J: image   L: audio …` using the player's actual keybinds, clickable/
   tappable (replaces the legacy button row visually). **Key feedback:**
   press flashes the label blue; a miss or false alarm flashes it red.
   "N remaining" bold top-right (already in v9.1, verified).
3. **Mode naming** — Brain Workshop canonical ladder: Dual (pos+sound),
   Triple (pos+color+sound), Quad (+image), Pentuple (+sound2).
   Non-canonical combos are listed ("Position, Image, Sound 2-Back"), as in
   the video. Settings footer shows the live name with "N-Back"
   ("Pentuple N-Back" → "Position, Image, Sound N-Back") updating as
   toggles change. Idle title keeps "Manual mode:"/"Standard mode:" prefix;
   in-session title is the bare mode name.
4. **Settings behavior** — interference rows step **12.5%** on Space/click
   (wrapping 100→0), fine ±0.5% on Left/Right. **Esc cancels** (full
   settings snapshot taken on open, restored on Esc — including theme;
   autosaved last-used overwritten with restored values), **Enter applies**.
   Paging between settings screens keeps editing the same snapshot.
   **No fake arrow cursor:** the ▶ marker is never shown; mouse hover
   highlights and selects the row, click modifies immediately (Brain
   Workshop mouse behavior), keyboard selection is a subtle background.
5. **Idle live adjust** — F3/F4 change trials in steps of 5 (min lowered to
   5, so 5+4 works), F5/F6 change speed in 0.10 s steps; bottom-left
   Session block updates instantly and renders **bold while adjusting**
   (~1.2 s). SPACE starts instantly, ESC cancels instantly to idle.
   **Zero animation:** transitions killed across arena/list/chrome, smooth
   scroll removed — hard cuts everywhere (user-chosen image-rotation
   animation and brain-view transitions untouched).
6. **Stats** — top-right format aligned: "X min Y sec done today in N
   sessions / … done in last 24 hours in N sessions", average label from
   modality initials ("PIANB average: 0.00", averaged over today's sessions
   of the same mode), "Today's Last 20:".

## Validation

- `node --check` clean on extracted script.
- Forbidden-claim greps clean: no "fluke", no "g-rating" UI text
  (`g-rating` remains only as pre-existing internal element ids; UI says
  Session Load Index).
- jsdom suite (stubbed AudioContext/speech/canvas): **38/38 passed, zero
  page errors** — Pentuple/Dual/listed mode titles, initials average,
  F3/F4 ±5 trials, F5/F6 ∓0.10 speed, bold-while-adjusting, interference
  Space 12.5 steps + arrow fine step, Esc discards / Enter applies,
  hover-selects, click-modifies, no visible fake arrow, sound-sets screen
  rows + click-select + Esc discard, ear fields persist + pan helper,
  session run with match-bar labels, remaining counter, stimulus
  blank-after-flash with crosshair staying, press-blue / error-red label
  feedback, ESC cancel, flash default 1.0.

## Named partials

- Ear panning does not apply to spoken letters/words (speechSynthesis
  cannot pan) or uploaded sound files (plain `Audio` element); synthesized
  sounds and tones pan correctly. Stated in the Sounds screen note.
- Brain Workshop sound sets that Steel Trap doesn't have (corsica-letters,
  morse, nato, numbers, piano) are not faked; existing sets are presented
  in the same format.
- Reverse (crab-back) block presses get press feedback but no per-trial
  error flash (scored per block, as before).
- Rendered look/feel remains Patrick's call — jsdom verifies DOM/CSS/logic,
  not pixels or audio.
- v9.1 partials carried unchanged (feature screens restyled plain rather
  than list screens; pause restarts current trial interval; F-keys may be
  intercepted by some browsers, list is clickable as fallback).
