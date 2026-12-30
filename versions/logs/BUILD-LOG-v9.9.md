# Steel Trap v9.9 — Training Grounds

Built from v9.8 (793,805 B) → v9.9 (826,322 B). Single file, offline,
same `steeltrap_*` keys plus `steeltrap_training_<user>`. Not pushed.

## What Patrick asked for (2026-12-30)
Adaptive training in a separate window: tiers from extreme beginner to
extreme gifted (renamed, no "gifted"), nuanced ground-zero start, click
what to train and the game suggests the session, records save as
Training with the type, suggestions never thrown at the user. Three
adaptive types proposed; Mode 1 (end-of-session suggestions) and Mode 3
(live adaptation by goal) built now, Mode 2 (mid-session pause-and-choose
with 10-second score protection) deferred to next build. Placement test
included at his approval.

## How to use it (plain language)
1. Press **R** on the Play screen (or Other Screens → Training Grounds).
2. Pick a **goal**: Maximum N-Back, Interference Resistance, Speed,
   Visualization, or Emotional Calm.
3. Toggle **what to train** (Position, Audio 1/2, Image, Color, …).
4. Pick **adaptive mode**: 1 = suggestions after the session (default),
   3 = live adaptation during play, Off = just the suggested session.
5. Your tier/step, the promotion rule, and the exact suggested session
   are shown before you play. **Start suggested training session**, or
   take the optional **placement test** (~5 min, exit anytime).
6. After a session (Mode 1), a suggestion may appear: step up, step
   down, or sideways. Accept, Refuse, or Decide later — nothing changes
   unless you accept, and a refused suggestion is not repeated at the
   same score band. Mode 3 shows a small live indicator; click it to
   turn live adaptation off for that session.
7. Keyboard works everywhere (arrows/Enter/Esc); mouse optional.
   Your manual settings are restored after every training session.

## Tiers (8 tiers × 3 steps = 24 steps per track)
Ground Zero → Beginner → Building → Intermediate → Advanced → Expert →
Elite → Extreme. Progress is per goal + modality combo, persisted per
profile. Early tiers cap simultaneous streams (Ground Zero 1, Beginner 2).

| Goal | Step 1 (Ground Zero) | Step 24 (Extreme) |
|---|---|---|
| Maximum N-Back | 1-Back, 4.5s, 0% int., 10 trials | 7-Back, 2.5s, 50% int., 30 trials |
| Interference Resistance | 1-Back, 4.5s, 0%, 10 | 3-Back, 3.0s, 87.5%, 30 |
| Speed | 1-Back, 5.0s, 0%, 10 | 3-Back, 1.2s, 25%, 30 |
| Visualization | 1-Back, 5.0s, 0%, 10, image flash 1s then hold | 2–3-Back, 3.0s, 25%, 24 |
| Emotional Calm | 1-Back, 4.5s, 0%, intensity 1/5, 10 | 2-Back, 2.5s, 37.5%, intensity 5/5, 30 |

Interference steps use his 12.5% divisions. Promotion rule shown in UI:
80%+ twice at a step (or 90%+ once) suggests the next step; under 50%
suggests a step down; three sessions at 50–79% suggests a sideways move
(same difficulty, fresh never-repeating stimuli).

## Placement test
Escalating 12-trial blocks at steps 1, 4, 7, 11, 16, 21 (displayed
1-based). Score ≥80% earns the next block; 50–79% places at that block's
step; under 50% places at the previous block's step (Ground Zero if the
first block). Strong-through-all places at step 21 — Extreme is earned
through training, not placement. Optional, skippable, retakable, exit
anytime (Esc records Stopped early, no placement set). Result explained
in a panel; placement is framed as a starting point, not a label.

## Adaptive modes
- **Mode 1 (default):** end-of-session suggestion only; accept/refuse/
  later; refusal remembered per step + score band (no nagging).
- **Mode 3:** live, small, announced adjustments inside tier bounds,
  checked every 12 scored responses against recent accuracy (≥85%
  harder, ≤55% easier): Maximum N-Back moves N ±1 (bounded); Interference
  moves lure rate ±12.5% (bounded ±25) and regenerates remaining trials;
  other goals move speed ±0.1s (bounded ±0.6s). Never jumps tiers.
  Indicator click toggles it off for the session. Adjustments recorded.
- **Mode 2 (deferred):** mid-session pause-and-choose with 10s score
  protection. Records already carry `adaptiveMode`, so it slots in as
  mode 2 without a format change.

## Records
Training sessions save through the normal engine with full v9.7 detail
(per-mode interference %, speed, duration h/m/s, start/stop clock) plus
`training: {goal, goalLabel, tier, step, adaptiveMode, placement,
placementBlock, liveAdjustments}`, folder "Training", headline badge
"Training — Interference Resistance, Advanced" in Games Played and
Scores, detail line explaining exclusion. Training records are excluded
from Play-screen stats/averages/Last 20 and Scores analytics (same
treatment as Stopped early), always shown in history. Manual play
untouched; manual records carry no training badge.

## Validation
- `node --check` clean on all 4 script blocks; zero external references.
- jsdom suite 1: **44/44** — tiers/params, R opens, keyboard nav/Esc,
  Ground Zero session, record badge/folder/detail, Mode 1 suggest →
  refuse → no-nag → accept → step+1 + next session, stopped-early
  training recorded, placement weak→Ground Zero, placement strong
  advances and places Building, Mode 3 live interference +12.5% within
  bounds + indicator + record, manual record unbadged, keybinds/channels
  intact, persistence across reload, zero page errors.
- jsdom suite 2: **11/11** — plateau sideways (accept = fresh session),
  step-down suggestion, Visualization/Emotional tracks launch, Other
  Screens entry, Games Played badge, manual settings restored.
- One bug found and fixed during validation: initial selection could
  point at a heading row (no visible highlight); render now fixes
  selection before building rows.

## Partials
- Mode 2 deferred (above). Audio channels 3–6 are manual-play only;
  Training Grounds modality picker covers Position, Audio 1/2, Image,
  Color, Relational, Rotation, Arithmetic, 3D Spatial.
- Mode 3 N changes redefine match distance for remaining trials
  (stimuli already generated); match frequency may dip briefly after an
  N change. Interference changes regenerate remaining trials.
- Rendered look/feel is Patrick's play-test call; jsdom verifies DOM,
  flow, records, and math, not pixels.
