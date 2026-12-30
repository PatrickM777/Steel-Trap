# Steel Trap v9.3 — Build Log

**File:** `steel-trap.html` — 678,482 bytes (v9.2: 668,549), single self-contained
file, offline, same `steeltrap_*` storage keys, all features retained.
**Not pushed to GitHub.**

## What Patrick asked for (2026-12-29)

> "you can fine tune the steps even more. you can have it set to whatever
> increment you want. make an increment box you can check. then you set
> increment in the box. increments are all variations on how to break it down
> into equal parts at 100% including 12.5%. otherwise if you don't check it,
> you set it down to the 1%. make this the same way for all percentages that
> are adjustable"

## The mechanism (same for every adjustable percentage)

- **Increment box checked:** step size is an equal division of 100% —
  `100/n` for n = 1..20 (100, 50, 33.33, 25, 20, 16.67, 14.29, **12.5**,
  11.11, 10, 9.09, 8.33, 7.69, 7.14, 6.67, 6.25, 5.88, 5.56, 5.26, 5),
  presented as "1/8 of 100% (12.5%)". Stepping **snaps to multiples** of the
  chosen increment (from 40% at 1/8, up → 50%, down → 37.5%).
- **Increment box unchecked:** the percentage adjusts in **1% steps**
  (exactly ±1, preserving any fraction — 87.5 → 88.5; type an exact value in
  the legacy form inputs anytime).
- Space/click steps up; Right/Left step up/down. Stepping up past 100 wraps
  to 0 (v9.2 behaviour) for all rate percentages; volume and stimulus
  weights clamp at 100 instead. Stepping down clamps at 0.
- Values stored precisely (33.333333), displayed cleanly (33.33%).

## Percentages covered (full audit)

Paged list screens (companion rows: "<label> increment steps : On/Off" plus
"Increment : 1/n of 100% (x%)" shown only while on):

- Game Type screen: Interference (tricky stimulus generation)
- Interference & Distractors screen: classic interference rate,
  similarity-group lure rate, image/color/audio distractor rates
- Emotional Impact screen: flash rate
- Frequency screen: volume

Legacy forms (checkbox + division picker injected beside each input, cfg and
setup mirrors kept in sync, spinner `step` follows the mechanism):

- All of the above in both cfg-* and setup-* forms
- Interference matrix: per-modality classic rates (11 modalities) and group
  rates (9 group-supported modalities), each with its **own** increment
  setting
- Stimulus Library weight %: one shared increment control in the library
  header governing all weight spinners (weights are per-item relative values,
  so one mechanism rather than 95 checkboxes)
- Brain Anatomy explorer interference % (scratch value; its increment choice
  persists with setups, the explorer value itself remains unpersisted as
  before)

## Defaults (preserve v9.2 feel)

- Classic interference, group interference, per-modality matrix rates,
  anatomy interference: **ON at 1/8 (12.5%)** — identical to v9.2 stepping.
- Stimulus weights: **ON at 1/20 (5%)** — identical to the old spinner step.
- Distractor rates, emotional flash rate, volume: **OFF (1% steps)**;
  their remembered divisions default to 1/4, 1/20, 1/10 respectively for
  when the box gets checked.

## Persistence

- Per-setting on/off + division stored in `pctIncState`, carried in saved
  setups and last-used settings as `pctIncrements`.
- Old setups / last-used settings without `pctIncrements` load with values
  unchanged and increment defaults applied (verified).
- Esc-cancel on paged settings discards increment changes along with values
  (snapshot includes `pctIncrements`; verified). Enter applies.
- Setup-screen edits carry increment state through `syncConfigFromSetup`
  (no reset).

## Behaviour change to note

- Space/click on a percentage row now **steps** it (previously Space prompted
  for a typed value on non-interference percentages). Exact values can still
  be typed in the Full Setup / legacy form inputs.

## Validation

- `node --check` clean on the extracted script.
- Forbidden-claim greps clean (g-rating appears only as pre-existing internal
  element ids; no fluke-odds text).
- jsdom suites **81/81 + 15/15 passed, zero page errors**, including:
  defaults per setting; snap up/down from off-multiples; wrap and clamp
  rules; every division 1/1–1/20 reaching exactly 100 in n steps; 1%
  stepping when off (list screen, interference + flash rate); companion
  rows appearing/hiding; division row labels; Esc-discard restoring both
  value and increment state; persistence round-trip and old-setup load;
  companion checkbox/select sync across cfg/setup/matrix mirrors; weight
  spinner step following the mechanism; regression (V theme, F1/F2,
  SPACE start → ESC cancel).
- One real bug caught by tests and fixed: 4-decimal rounding broke snapping
  for divisions like 1/6 (33.3333 stuck); values now round to 6 decimals.
- Caveat as before: no headless browser here, so rendered look is Patrick's
  call; behaviour is verified through DOM/keyboard simulation.

## Named partials

- Stimulus weights share one increment control (header) rather than a
  checkbox per item.
- Anatomy explorer interference value itself is still not persisted
  (pre-existing); only its increment choice is.
- Unchecked 1% stepping preserves fractions (87.5 → 88.5) rather than
  snapping to whole percents.
- v9.2 partials carried unchanged (ear panning limits, reverse-block error
  flash, rendered look unverified).
