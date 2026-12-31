# Steel Trap v10.16 — similarity/complexity off the main screen

Patrick (2026-12-30, on v10.15): "YOU MESSED UP ON IMAGE SIMILARITY
AND COMPLEXITY. YOU HAVE IT SHOWING ON MAIN SCREEN. ONLY THE IMAGES
WORD OR WHATEVER YOU HAD BEFORE SHOULD SHOW. WHEN YOU CLICK ON I AND
GO INTO IMAGES, YOU SHOULD BE ABLE TO ADJUST BOTH SIMILARITY AND
[COMPLEXITY] BY 0.5 INCREMENTS THERE"

He was right: v10.15 put F7/F9 "Image Similarity ±0.5" lines in the
Play/main shortcut list and −0.5/+0.5 steppers + tick bars on the
Play-config (cfg-*) controls. v10.16 puts it back where he wants it.

## What changed (only this; all features retained)

- **Play/main screen clean as before:** shortcut list shows just the
  words (I: Select Images, S: Select Sounds, E: Emotional Impact…).
  F7/F9 similarity lines removed from the home and in-session key
  lists. No similarity/complexity steppers, tick bars or readouts on
  the main screen (CSS guard: `#sec-arena .st1015-stepper` never
  renders, arena config-grid stays hidden as before).
- **Half steps live inside the settings pages:** press **I** →
  Image complexity / Image similarity rows (0.5-10, half steps):
  click / Space / Right = +0.5, Left = −0.5, value shows one decimal
  + tick bar, clamped 0.5–10. Same on **S** (Sounds, channels 1–6)
  and **E** (Emotional).
- **Full Setup keeps its steppers** (it's a settings screen): the
  −0.5/+0.5 buttons + tick bar now attach only to `setup-*` selects
  (image/audio/emotional, 6 controls), never to Play-config `cfg-*`.
- **F7/F9 still work silently** (Shift = complexity), just not
  listed on the main screen.

## Exact click path for Patrick

Main screen: only **I: Select Images** shows. Press **I** → click
**Image similarity (0.5-10, half steps)** row: **2.0/10 → 2.5/10**,
again → **3.0/10**. Image complexity row works the same. Esc back.

## Validation

- `node --check` clean on all 6 script blocks; zero external refs.
- jsdom **12/12, zero page errors**: 6 steppers, all in Full Setup;
  none inside `#sec-arena`; none beside cfg-img-sim/cx; main key list
  shows "I: Select Images" with no Image Similarity/F7/F9; Images
  page similarity click 2.0→2.5→3.0, complexity click 2.0→2.5; Esc
  back to clean main; F9 silently +0.5.
- Sounds page: 12 half-step rows (channels 1–6 cx+sim); Emotional
  page: complexity + similarity half-step rows. Zero errors.

## Partials (honest)

- Rendered look is Patrick's play-test call (no screenshot renderer).
- Not pushed to GitHub (per instructions).
