# Steel Trap v10.15 — 0.5 increments made obvious everywhere

Patrick (2026-12-30, on v10.14): "I DONT SEE 0.5 INCREMENTS IN
SIMILARITY AND COMPLEXITY IN NEW FILE"

He was right about what was on screen. The half steps existed inside
the v10.14 dropdowns (20 options, 0.5–10), but a closed dropdown
showed a plain integer ("2"), paged settings showed "2", and records
showed "2/10" — nothing visible said 2.5 exists until you opened the
dropdown. Worse, paged settings wrapped from 10 back to 0.5 on one
more click. v10.15 makes every half step visible and clamps the dial.

## What changed (all 24 complexity/similarity controls)

Controls covered: Images, Sounds channels 1–6, Emotional Impact —
in paged settings (I / S / E pages), Play config, and Full Setup
(cfg-*/setup-* img/aud/emo/aud1–6 cx/sim). Training Grounds has no
complexity/similarity controls (tier-driven), verified.

- **One decimal everywhere:** option text, paged values, readouts and
  records always show 2.0, 2.5, 3.0 … (`stFmtExt` now always
  `toFixed(1)`), e.g. record text "similarity 2.5/10".
- **Paged settings (I/S/E):** row labels read "(0.5-10, half steps)";
  value shows `2.5/10 ██▌░░░░░░░` — 10-segment tick bar, half segment
  = the .5. Click row or Space = +0.5, Right/Left arrows = ±0.5,
  **clamped at 0.5 and 10** (no wrap). Page notes state this plainly.
- **Play config + Full Setup:** every level dropdown now has visible
  **−0.5 / value / +0.5** stepper buttons and the tick bar beside it,
  so the half steps are on screen without opening anything. Steppers
  fire input/change, so Full Setup ↔ Play config sync is unchanged.
- **F-keys:** F7 = image similarity −0.5, F9 = +0.5 (Shift+F7/F9 =
  image complexity ∓0.5), on the Play screen and during play (during
  a session it applies from the next session; running pool untouched).
  Listed in the Play-screen key list, in-session key list, and Help.
  F1–F6 unchanged (N / trials / speed).

## Exact click path for Patrick

Press **I** → **Image similarity (0.5-10, half steps)** row → click it
(or Space / Right arrow) once: **2.0/10 → 2.5/10**, tick bar gains a
half segment. Click again: **3.0/10**. Left arrow steps back down.
Or on the Play screen: **F9** = similarity +0.5, **F7** = −0.5.
In Full Setup, use the **−0.5 / +0.5** buttons beside each dropdown.

## Validation

- `node --check` clean on all 6 script blocks; zero external refs.
- jsdom **35/35, zero page errors**: 24 selects × 20 stops, one-decimal
  options, stepper+tick bar on every control; +0.5 button 2→2.5→3,
  −0.5 back, clamp 0.5/10; login; Images page click/Right/Left/Space
  2→2.5→3→2.5→3, clamp no-wrap; Sounds channel 1 click/Right,
  channel 6 label; Emotional 6.0/10; F9/F7 ±0.5, Shift+F9 complexity
  only; record description "complexity 2.5/10, similarity 2.5/10".

## Partials (honest)

- Rendered look of steppers/tick bars in light/dark is Patrick's
  play-test call (no screenshot renderer here).
- F7/F9 during play changes the setting for the next session only —
  by design, so a running session's pool/score stay exact.
- Not pushed to GitHub (per instructions).
