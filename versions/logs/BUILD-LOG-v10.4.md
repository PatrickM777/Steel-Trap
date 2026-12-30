# Steel Trap v10.4 — Build Log

**Date:** 2026-12-30
**File:** `steel-trap.html` — 850,050 bytes (v10.3: 845,451), single file, offline, zero external references, same `steeltrap_*` keys, all features retained. Not pushed to GitHub.

## Patrick's request

> "make it so the different words for modes turn green when you get the answer correct and turn red when it is incorrect. for instance if audio is correct it turns green. if incorrect the audio word turns red"
> "all do this including color"
> "when i say turns green when correct red when incorrect, i mean the words"

## What changed

The **word text itself** of each active modality's in-session label (the bottom match bar: "A: position", "L: audio 1", "D: color", …) turns **green when that modality's answer is correct** and **red when incorrect**. Not a background box, border, icon, or the stimulus — the letters of the word. A secondary ✓/✗ marker plus bold + underline rides along so it reads without color vision.

- **Every modality, no exemptions:** position, image, audio 1–6, **color** (the word "color" itself turns green/red; the match bar sits below the grid so the word stays readable whatever color stimulus is in the cell), relational, arithmetic, rotation, spatial-rot, 3D spatial, video. Mirror and block-reversal judgments color the word too.
- **Independent per modality:** audio can be green while image is red at the same moment.
- **Timing:** hit / false alarm color the word **at the press** (press-time judgment mirrors `evaluateTrial`'s match rules exactly, mirror included, via new `wordFeedbackMatch()`); a miss turns red **at trial end**; block-reversal judges at block end (`scoreRevBlock`). Color holds ~0.9s, then returns to neutral. A repeat press does not erase the judgment color. The pre-existing blue press flash remains for warm-up trials and reverse-block presses; judgment green/red supersedes it.
- **Correct rejections stay neutral** — no press, no color — so green always means "you pressed and were right" and the bar isn't constantly green.
- **Readable both themes:** light green `#178a3c`, dark green `#4ade80`; red `#d23b3b` / dark `#ff7b7b` (existing).
- **Toggle:** "Mode word feedback (green correct / red incorrect)" in paged settings → *Setups and appearance*, and in the full Setup screen. **Default ON.** Persisted in saved setups + last-used (`wordFeedback` in the settings object); old setups without the field default ON.
- Help text mentions the feedback and where to toggle it.

## Implementation notes

- `window.bw92Result(act, res)` (v9.2 match-bar layer) now maps HIT → `bw9-ok` (green), MISS/FA → `bw9-err` (red), CR → neutral, gated by the toggle. Previously it only flashed red for MISS/FA.
- `evaluateTrial` now reports HIT as well as MISS/FA; `registerPlayerInput` judges the first press immediately; `scoreRevBlock` reports its result. Scoring/records unchanged — feedback only.

## Validation

- `node --check` clean on all 5 script blocks; zero external references.
- jsdom scripted suite **39/39, zero page errors**: labels exist for all 15 modalities; audio HIT word green at press (computed text color `rgb(23,138,60)`), image FA red (`rgb(210,59,59)`), simultaneously independent; **color word green on correct**; repeat press keeps green; position MISS red at trial end; correct rejection neutral; all 15 modalities green on HIT and red on MISS; dark-theme green `rgb(74,222,128)`; words return to neutral after hold; toggle default ON, OFF suppresses feedback, settings round-trip persists OFF, old setup defaults ON.

## Partials

- Rendered feel (exact green/red shades, 0.9s hold, ✓/✗ marker width shift) is Patrick's play-test call.
- The objective/mode title line words are not colored; the in-session match-bar mode words are the feedback surface.
