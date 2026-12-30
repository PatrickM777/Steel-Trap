# Steel Trap v9.7 — Build Log

**File:** `steel-trap.html` — 759,997 bytes (v9.6: 726,070), single
self-contained file, offline, no external references. Same `steeltrap_*`
localStorage keys (records still `steeltrap_records_<user>`). All v9.6
features retained. Not pushed to GitHub.

## Bug reports (Patrick, 2026-12-29/30)

1. "i still see no saved records of my game when i click on daily
   progress/scores. please make it so my scores save." Plus his record
   spec: per-thing interference % next to that thing only, speed, time in
   seconds/minutes/hours, time of day started and stopped, everything
   recorded even if exited while playing, exited games marked "stopped
   early" or similar next to the record.
2. "steel trap logo doesnt look good in the middle of the matrix. make it
   look better." + "circle in middle of steel trap logo is ugly and
   blotchy touching other parts of symbol"
3. "i notice i have to use mouse to move up and down. fix this. let me use
   mouse but not need to"
4. "on relational game type and probably on other ones too, the words
   showing the objective of game are in a bad spot and covered by matrix
   or other words. fix this and make it clean"

## Root cause of empty Daily Progress / Scores (reproduced in jsdom on v9.6)

**The records were saving. The Scores screen itself could never be seen.**

The Setup section (`#sec-setup`) was missing two closing `</div>` tags
(config-grid + sec-setup). Every section after it in the DOM —
Challenges, Controls, Brain Anatomy, Transfer Tests, Library, **Scores**,
Nutrition — was therefore nested *inside* `#sec-setup`.
`switchNav('scores')` set `#sec-scores` to `display:block` and
`#sec-setup` to `display:none` — and a child of a `display:none` parent
is invisible no matter what. Reproduced: after a completed game the
record existed in `steeltrap_records_Patrick`, Games Played (Y, a fixed
overlay) showed it, the Scores container even contained the row in the
DOM — but its ancestor chain contained `sec-setup: display:none`, so
Patrick saw no records. The same bug made Library, Nutrition, Brain,
Controls, Challenges and Transfer invisible as sections.

Fix: the two missing closing tags restored before the Challenges
section, with a comment. Verified: every section is now a direct child
of `#main-app` and actually visible when selected (computed-style
ancestor walk in tests).

Second, real data-loss paths also reproduced on v9.6 and fixed:

- **Esc-cancel before the first scored trial recorded nothing** (v9.6
  deliberate: "no score yet"). At slow speeds (e.g. 5 s/trial 2-back)
  that is the first ~15 seconds of every game.
- **Window/tab close before the first scored trial recorded nothing**
  (same threshold in the `beforeunload` handler).
- Navigating away / logging out mid-game recorded nothing and left the
  session running behind the other screen.

## Records — Patrick's spec, implemented exactly

Every exit path now records a full game record, no minimum-trial
threshold: natural finish, End & save button, Space/E early end, Esc
cancel, window/tab close (`beforeunload` + `pagehide`, double-fire
guarded to one record), navigating to another screen mid-game, and
logout mid-game.

- **Stopped early:** any game that did not finish naturally carries
  `stoppedEarly: true` and a visible **"Stopped early"** badge next to
  the record in both Daily Progress / Scores and Games Played, and in
  the detail text. Stopped-early games are **always shown** in both
  record lists and **excluded** from Play-screen stats, averages,
  Today's Last 20, time-today, session numbering, adaptive N, challenges
  and the Scores analytics averages (stated in both UIs). Natural finish
  has no badge.
- **Per-modality interference next to the modality:** each active
  modality's effective interference (global classic/similarity-group
  rates with per-modality overrides winning) is stored
  (`interferenceByMod`, `detail.perMod[m].interferenceLabel`) and shown
  on that modality's line, e.g. `Image — interference 87.5%: 8 right / 2
  wrong = 80%`. A modality with no interference (off, or rate 0) shows
  **no interference % at all** next to it — e.g. plain `Position: ...`.
  Classic only: `interference 87.5%`. Group only:
  `interference (similarity-group) 50%`. Both:
  `interference 87.5% classic + 50% similarity-group`. Active modalities
  appear in the record even with 0 scored trials.
- **Speed:** `speedSecPerTrial`, shown as "Speed: 2.5 sec/trial" in
  headline and detail, both screens.
- **Time in hours/minutes/seconds:** `durationHMS`, shown as
  "Time played: 0h 4m 32s" (headline shows the same).
- **Time of day started and stopped:** `startedAt`/`stoppedAt` ISO plus
  `startTimeText`/`stopTimeText` clock times with seconds, shown as
  "Date: 12/30/2026 · Started 6:42:10 PM · Stopped 6:46:42 PM" and in
  the headline ("Started … Stopped …").
- Retained from v9.6: score, total %, total right/wrong, full settings
  description, named setup, per-mode right/wrong/% with
  hits/misses/false alarms/correct rejections, load index, legacy fields,
  CSV (appended columns: Stopped Early, Started, Stopped, Duration
  h/m/s, Per-mode interference), backup coverage.
- **One store, one format:** Daily Progress / Scores now lists the
  detailed records first (newest first, folder filter still applies,
  legacy scoresheet table kept below it) using the *same* shared
  formatter (`recordDetailLines`/`recordHeadlineHtml`) as Games Played,
  reading the *same* `steeltrap_records_<user>` store. Empty state names
  the profile and explains records live in this browser/profile/file
  copy. Finish alerts/HUD now say "Saved to Daily Progress / Scores and
  Games Played (press Y)" / "STOPPED EARLY — recorded in …".

Example (real scripted session, Esc exit at 2.5 s/trial, image-only
interference — note Position has no interference %):

```
Game: Position, Image 2-Back  [Stopped early]
Date: 12/30/2026 · Started 4:53:54 PM · Stopped 4:53:57 PM
Status: Cancelled — Stopped early (shown in history; excluded from averages / Last 20) · Folder: General
Settings: Position + Image · 2-back · 2.5 sec/trial · flash 1s · 20 trials · classic interference off · similarity-group lures off · Image override: classic 87.5%, group off; Position override: classic off, group off · images: regular set, complexity 1/5, similarity 1/5 · distractors: off · adaptive N off · emotional impact off · frequency layer off · light theme
Speed: 2.5 sec/trial · Time played: 0h 0m 3s · Trials played: 2 of 20 planned (0 scored)

Per-mode results (right = hits + correct rejections; wrong = misses + false alarms):
  Position: 0 right / 0 wrong = —  (hits 0, misses 0, false alarms 0, correct rejections 0)
  Image — interference 87.5%: 0 right / 0 wrong = —  (hits 0, misses 0, false alarms 0, correct rejections 0)

TOTAL: 0 right / 0 wrong = 0%  (0 scored responses) · Session Load Index 70
```

## Logo redesign

Old idle mark: "Steel" / crude jaw arc with zigzag teeth and a filled
center circle / "Trap", stacked tall in the center cell. New mark, idle
center of the matrix with Brain Workshop-style empty space around it:

- One open bear trap, side view: clean semicircular jaw, seven inward
  teeth with even spacing, straight base bar, small hinge rings where
  jaw meets base.
- **No center circle/pan/blob.** The only center element is a small
  detached trigger **ring** (outline only, one restrained blue accent)
  floating with clear negative space between it and the teeth above and
  the base below — nothing touches, nothing merges.
- **STEEL TRAP** wordmark in letterspaced capitals under the mark, short
  rule beneath. Plain steel tones via theme variables (light primary,
  dark variant automatic), no gradients/glow.
- Sized to sit inside the center cell with breathing room
  (`clamp(92px, 14.5vmin, 128px)` wide vs 19vmin cells); idle only —
  session replaces it with the crosshair, no layout shift.
- Same mark on the login screen. Desktop `.ico` untouched, per spec.

## Keyboard operability (mouse optional, never required)

- Every screen: **Up/Down** move a visible selection (subtle background
  highlight + thin outline, no fake arrow cursor), **PageUp/PageDown**
  jump 10, **Home/End** first/last, **Enter/Space** activate,
  **Left/Right** adjust number/range/select/checkbox values, **Esc**
  back (existing stack). Selection scrolls into view; after a screen
  change the first sensible item is selected; selection is never lost
  (500 ms watchdog re-seeds it, without stealing focus from text fields).
- Play: arrows walk the shortcut list, Enter opens the selected screen.
  **Space still starts the session** unless Patrick has explicitly
  arrowed to a shortcut first.
- Paged settings: existing keyboard handling unchanged. Games Played:
  arrows walk games, Enter/Space expand/collapse detail. Scores: arrows
  walk buttons/filters/records, Enter collapses/expands a record.
  Library, Saved Setups, Stimulus Library, Help/Other (list screens),
  feature screens: same selection model over their buttons/inputs/links.
- Typing in text inputs: untouched (arrows edit text). In-session keys
  (match keys, P, F8, Esc) untouched. Mouse clicks work everywhere and
  sync the selection.

## Objective text placement (all modes audited)

What was wrong: there was no dedicated objective line. Mode captions
(relational subtext, arithmetic/spatial/video/rotation captions) sat in
flow **below the grid inside the full-screen flex container**, so grid +
match bar covered them or pushed them off-screen; relational word box,
arithmetic, rotation object, video and distractor panels had the same
problem. Challenge banner and adaptive notice collided with the title.

Fix, consistent across modes:

- **Objective line:** one clean line centered **below the mode title,
  above the matrix** (fixed, top 76px; 136px on narrow windows, 64px on
  short windows), max-width 640px/92vw, wraps, plain dim text on theme
  background, clear of shortcut list (left), stats/remaining (right),
  match labels (bottom). Idle and in-session. Text is generated from the
  exact selected modes/rules, e.g. relational: "Objective: press the
  match key when the position / relation (same kind of word
  relationship, words may differ) is the same as 2 trials ago."
  Reverse/crab-back, mirror, arithmetic-result, lit-block/camera,
  video-clip, rotation, emotional ("stay calm and keep playing") all
  have their own wording.
- **Auxiliary panels** (relational words, arithmetic, rotation object,
  video, distractor): fixed clean band above the match labels
  (bottom 96px, 86px narrow), centered, theme background; matrix shrinks
  and lifts while one is up so nothing is covered.
- **3D blocks canvas:** replaces the grid area (centered overlay, grid
  hidden) instead of stacking under it.
- End & save moved to bottom-right, clear of match labels and aux band.
  Challenge banner/adaptive notice moved below the objective line.
  Calm-rating bar lifted above match labels.

## Validation

- `node --check` clean on all 3 script blocks; zero external references.
- jsdom records suite **101/101, zero page errors**: image-only
  interference 87.5% (Image line shows it, Position line has no
  "interference"), both classic+group on both modes, natural finish (no
  badge, math sums exact), reload persistence in both screens, and every
  exit path before scored trials — Esc, End & save button,
  `beforeunload`, `pagehide`, navigate-away, logout — each records one
  Stopped-early game with clock times, h/m/s, speed, interference;
  beforeunload+pagehide together = single record; stopped-early excluded
  from stats/session number; old-format record renders in both screens.
- jsdom keyboard suite **32/32**: Play arrows/Home/End/PageDown, Enter
  opens Scores, Scores record selection + Enter collapse/expand, Esc
  back, Y history arrows/Enter/Esc, C settings arrows/Esc, L library,
  T setups, mouse click still opens Scores, input arrows not hijacked.
- jsdom objective/logo/sections suite **39/39**: objective text correct
  for dual, relational, arithmetic, 3D blocks, video, rotation, spatial
  rotation, image+position, reverse, mirror, emotional; objective fixed
  placement; aux panels fixed band; spatial fixed overlay; relational
  session shows box + objective with matrix shrunk; **every section
  actually visible when selected** (nesting-fix regression); logo idle
  light/dark, wordmark, detached ring, no pan/filled dot, hidden in
  session.
- v9.6 reproduction documented above (record saved, Scores invisible;
  Esc/close before scored trials = no record).

## Partials / notes

- Rendered look/feel (logo in the matrix, objective line spacing,
  keyboard highlight) is Patrick's play-test call; jsdom verifies DOM,
  computed position/z-order zones and text, not pixels.
- Records are per browser + per profile name + per file origin: if he
  played an older copy (e.g. a Downloads duplicate or the chat preview),
  those records live under that copy's storage. Guidance for Patrick:
  always open the same **Steel Trap.html** from his desktop shortcut and
  log in with the same profile name, so records accumulate in one place.
  Full backup export/import moves them.
- Stopped-early games with 0 scored trials show 0 right / 0 wrong; they
  are proof the exit was recorded, and they never touch averages.
