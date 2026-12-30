# Steel Trap v10.10 — word feedback timing fix

Patrick (2026-12-30): "it still lights up at the wrong times. fix it"
Restated spec: no checkmark, no X. Word turns green only if he clicks/presses
the mode and is correct; never green without a press. Wrong press, or no press
in time on a match (error/miss), turns the word red — no X.

## Root causes found (all in v10.9, reproduced by code audit)

1. **Double flash (main cause).** A press colored the word immediately, then
   `evaluateTrial` colored it AGAIN when the next trial began. The word
   re-lit during the following trial, reading as a judgment of that trial.
2. **Hold crossing trials.** The 900 ms hold ran into the next trial and the
   re-flash extended it to ~1.8 s — at fast speeds, into the trial after.
3. **Held-key auto-repeat.** Modality keydowns had no `e.repeat` guard, so
   holding a key registered presses (and colors) in later trials.
4. **Paused presses.** Presses registered behind the pause overlay, judged
   and colored where he could not see them.
5. Press-time and final judgment were two separate match implementations
   that could in principle diverge (mirror/relational/arithmetic/etc.).

## Fixes

- One `trialMatch(act, idx)` judges both press-time color and final score.
- Each trial/modality colors **exactly once**: press → green (correct) or
  red (mismatch) at the press; evaluate never re-flashes a pressed modality.
- Miss (unknowable until the response window closes — showing it earlier
  would reveal the match while a press could still count) turns red at the
  boundary, holds ~700 ms. Correct rejections stay neutral: green only ever
  means he pressed and was right.
- Press colors clear at the trial boundary; a very late press (<450 ms
  before the boundary) finishes a short 650 ms total, continuously, never
  re-lit. Colors clear on session start, and shortly after session end.
- `e.repeat` ignored for modality keys; presses ignored while paused.
- Match-bar rebuilds preserve a judgment color mid-hold.
- No ✓/✗ glyphs anywhere in the file (verified by grep); in-session labels
  are word text only, color only. Block-reversal (crab-back) still judges
  once at block end (judging a press mid-block would leak the block answer).

## Validation

- `node --check` clean on all 5 script blocks; zero external references.
- jsdom matrix **84/84, zero page errors**: all 15 modalities (incl. Color,
  Audio 1–6) correct-press green / wrong-press red / no-press miss red;
  lure (n−1 match) press red; double-press single judgment; color == scored
  HIT/FA/MISS in sessionLogs; boundary clearing; late-press grace; warm-up
  neutral; correct-rejection neutral; paused press ignored and unscored;
  held-key repeat does not press in the next trial (real keydown events);
  no check/X glyphs in match bar.
- Live session regression: start, trials advance, press judged, session
  completes and logs, zero errors.

Partial: exact hold/grace feel on Patrick's screen is his play-test call.
Not pushed to GitHub.
