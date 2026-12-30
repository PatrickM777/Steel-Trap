# Steel Trap v9.6 — Build Log

**File:** `steel-trap.html` — 726,070 bytes (v9.5: 691,640), single self-contained
file, offline, no external references. Same `steeltrap_*` localStorage keys
(records still `steeltrap_records_<user>`; one possible new side key,
`steeltrap_records_<user>_corrupt_<timestamp>`, only if unreadable history is
found and preserved). All v9.5 features retained. Not pushed to GitHub.

## Bug report (Patrick, 2026-12-29)

> "score didn't save for game. i want score, a description of settings, speed,
> individual mode right wrong number and percentages plus total percentage to
> save in games played"

## Root cause (reproduced in jsdom on v9.5 before fixing)

Plain natural completion, End & save mid-game, Space mid-game, the E key, and
pause/resume **did** save in v9.5. But several real paths silently lost the
score, and one display bug made saved games look unsaved:

1. **End & save before the first scored trial silently aborted.** If he ended
   a session before trial N+1 was evaluated (e.g. ~15 s into a slow 5 s/trial
   2-back), `endSessionEarlyAndSave()` called `abortGame()` — no record, no
   message. Reproduced: 0 records.
2. **Esc-cancel discarded the whole session** with no record and no trace,
   however far into the game he was. Reproduced: 0 records.
3. **The save itself was unguarded.** `sessionSaved` was set to `true`
   *before* writing, and `JSON.parse` / `localStorage.setItem` had no
   try/catch. Corrupt history JSON threw (it also broke login rendering —
   reproduced), and a full browser storage (uploaded images/sounds, fresh-set
   archive and records all share the same localStorage quota) would throw,
   lose the record, show no warning, and block any retry because the session
   was already marked saved.
4. **Play-screen average always read 0.00.** `bw9Stats()` compared the current
   modes against *all* `modStats` keys, including the null entries for
   inactive modes, so it never matched — "PINB average: 0.00" even right after
   a saved game, which looks exactly like "score didn't save."
5. Minor: recorded duration said "7t" for a 6-trial game
   (`currentTrial + 1` after the final increment), the trial in progress was
   not scored on early end, and the final crab-back/reverse block could go
   unscored (`scoreOpenReverseBlock()` bailed out because finish had already
   set `isRunning = false`).

Which exact path Patrick hit is unknowable from here; all of them are fixed.

## Fix — reliable saving

- Every finish path (natural completion, End & save button, Space, E key,
  window close) saves through one `saveGameRecord()` that never throws:
  corrupt history is preserved under a `_corrupt_<timestamp>` side key instead
  of killing the save (and login); if storage is full it retries with a slim
  record (raw settings snapshot dropped, full description + score detail
  kept, and he is told); the write is **verified by reading it back**, and
  only then is the session marked saved. Total failure shows a loud warning
  with the score, and the record is kept in memory and retried on window
  close — never silent.
- **End & save always saves**, even with 0 scored trials (shown as 0 scored).
- **Cancelled sessions:** Esc-cancel after at least one scored trial saves a
  clearly marked **Cancelled** record (partial right/wrong shown in Games
  Played) that is **excluded from every stat** — time today, last 24 h,
  average, Today's Last 20, session number, adaptive N, challenges. Cancelling
  before any scored trial records nothing (there is no score yet) and the
  status line says "CANCELLED — NOT SAVED (no scored trials yet)".
- The trial in progress is scored on early end/cancel (double-scoring the
  final trial is guarded); final reverse block is scored; trials-played count
  is exact; finish/early-end alerts confirm "Saved to Games Played (press Y)"
  with right/wrong counts.
- All record readers use a safe parser, and scoresheet/CSV/profile rendering
  tolerates old-format records missing fields (shown as "—", no crash).
- Play-screen stats are computed from the same records, cancelled excluded,
  duration from `durationSec`, same-mode average fixed.

## Detailed game records

Every saved game now carries, in addition to all legacy fields (`acc`,
`modStats` with pos/neg rates, `duration`, `lures`, `gRating`, settings
snapshot, sleep/energy/mood/etc. — existing consumers unchanged):

- `id`, date/time/timestamp, status, `cancelled`, folder
- `modeName` (e.g. "Position, Image 2-Back"; Dual/Triple/Quad/Pentuple
  canonical names preserved), `nLevel`
- `scorePct` / `totalPct`, total `right` / `wrong`
- `settingsDescription` — human-readable, full enough to recreate the
  session: modalities on, N, speed, flash, trials/timed minutes, classic
  interference on/off + %, similarity-group on/off + %, per-modality
  interference overrides, image/sound source (regular / fresh / uploads /
  named library) + complexity/similarity, sound set + ear assignment, video
  set/snippet, position layout, 3D camera speed/path/faces, image rotation,
  distractor channels + rates, mirror/crab-back (+ which modes), adaptive N,
  emotional impact on/off with channels/style/source/intensity/complexity/
  similarity/flash rate/duration, frequency layer on/off with
  mode/band/Hz/carrier/volume/adapt, theme
- `setupName` when a named saved/built-in setup produced the settings
  (exact match), or `"<name> (modified)"` if it was loaded then tweaked;
  setup description kept in `detail`
- `speedSecPerTrial`, `trialsPlayed`, `durationSec`
- `detail` object (version 2): all of the above plus flash, planned trials,
  scored trials, start/end ISO times, hits/misses/false alarms/correct
  rejections totals, and `perMod` — per modality: label, hits, misses, false
  alarms, correct rejections, **right, wrong, total, pct**, pos/neg rates.
  Right = hits + correct rejections; wrong = misses + false alarms.
  `modStats` entries also gained the same counts.
- CSV export gained appended columns (Mode, Setup Name, Score %, Right,
  Wrong, Speed, Trials Played, Duration Sec, Cancelled, Settings
  Description, Per-mode right/wrong/pct); existing column order unchanged.
- Backup export/import already covered every `steeltrap_*` key, records
  included — verified by round-trip test, no change needed.

Example record (scripted session; `settings` snapshot and legacy `modStats`
omitted here for length — both are in the real record):

```json
{
 "id": "g1798591837269_647324",
 "date": "12/30/2026", "time": "12:50:37 AM", "timestamp": 1798591837269,
 "folder": "General", "status": "Completed", "cancelled": false,
 "modeName": "Position, Image 2-Back",
 "setupName": "Morning Visual",
 "settingsDescription": "Position + Image · 2-back · 2.5 sec/trial · flash 1s · 6 trials · classic interference on at 87.5% · similarity-group lures off · images: fresh set (never repeats), complexity 1/5, similarity 1/5 · distractors: off · adaptive N off · emotional impact off · frequency layer off · light theme",
 "scorePct": 62.5, "totalPct": 62.5, "right": 5, "wrong": 3,
 "speedSecPerTrial": 2.5, "trialsPlayed": 6, "durationSec": 0.2,
 "nLevel": 2, "interval": "2.5s", "duration": "0.0m / 6t",
 "lures": "87.5%", "acc": "62.5%", "gRating": 103,
 "detail": {
  "version": 2, "cancelled": false,
  "modeName": "Position, Image 2-Back",
  "setupName": "Morning Visual",
  "setupDescription": "image+position practice",
  "settingsDescription": "(same as above)",
  "modalities": ["pos", "img"], "modalityLabels": ["Position", "Image"],
  "nLevel": 2, "speedSecPerTrial": 2.5, "flashSec": 1,
  "totalTrialsPlanned": 6, "trialsPlayed": 6, "scoredTrials": 4,
  "durationSec": 0.2,
  "startedAt": "2026-12-30T00:50:31.190Z", "endedAt": "2026-12-30T00:50:37.269Z",
  "scorePct": 62.5, "totalPct": 62.5, "right": 5, "wrong": 3,
  "hits": 2, "misses": 1, "falseAlarms": 2, "correctRejections": 3,
  "totalScored": 8,
  "perMod": {
   "pos": { "label": "Position", "hits": 1, "misses": 0, "falseAlarms": 1,
            "correctRejections": 2, "right": 3, "wrong": 1, "total": 4,
            "pct": 75, "posRate": 100, "negRate": 33.3 },
   "img": { "label": "Image", "hits": 1, "misses": 1, "falseAlarms": 1,
            "correctRejections": 1, "right": 2, "wrong": 2, "total": 4,
            "pct": 50, "posRate": 50, "negRate": 50 }
  }
 }
}
```

## UI — Games Played screen

- New plain Brain Workshop-style full screen, light/dark via the existing
  theme variables, monospace list, newest game first. Each row: date/time,
  mode name, score %, total right/wrong, speed, status (Cancelled marked in
  red, "not scored"). Click/tap a game to expand full detail: setup name +
  description, settings description, speed/trials/duration, per-mode
  right/wrong/% with hits/misses/false alarms/correct rejections, total
  right/wrong/%, load index, adaptive/calm notes. Old records show what they
  have; missing fields are "—".
- Reachable three ways, all consistent with existing chrome: **Y: Games
  Played** in the Play-screen shortcut list (and Y key), **Other Screens >
  Games Played**, and a **Games Played (detailed)** button on the Scores
  screen. Help text mentions Y.
- Back navigation uses the v9.4/v9.5 stack: "← Back (Esc)" button + Esc both
  return to wherever he came from (Play, Other Screens, or Scores — all
  tested). Game keys are trapped while the screen is open so Space can't
  start a session behind it; arrow/page keys still scroll.

## Validation

- `node --check` on extracted JS: clean. No external URLs in the file.
- v9.6 jsdom suite **106/106 passed, zero page errors** (the only filtered
  jsdom message is its "not implemented: navigation" for the backup-download
  anchor click), covering:
  - Scripted session with known hits/misses/false alarms: Position 3R/1W =
    75%, Image 2R/2W = 50%, total 5R/3W = 62.5%; all detail fields present;
    description contains interference classic+group+override, fresh source,
    complexity/similarity, distractors, emotional intensity, frequency
    band/Hz; record survives simulated reload; Play stats + Last 20 show it;
    average no longer 0.00.
  - Natural completion, End & save, End & save at 0 scored (v9.5 lost it),
    Space mid-session, E key, window-close — all save with correct status.
  - Esc-cancel with scored trials → marked Cancelled, excluded from stats;
    cancel before scored trials → no record, explicit not-saved status.
  - Corrupt history: login survives, new game saves, corrupt data preserved
    under side key. Quota: slim retry saves with description kept and user
    told; hard quota: loud warning, record kept for retry, session not
    marked saved.
  - History UI: opens via Y / Other Screens / Scores button, newest first,
    expand detail, cancelled marked, Esc and Back button return to origin.
  - Old-format and near-empty records render in history + scoresheet with
    "—" for missing fields, no crash.
  - Named setup saved with game; tweaked setup recorded as "(modified)".
  - Backup export → wipe → import round-trip restores records with detail.
  - Reverse/crab-back: both test blocks scored per mode.
  - Regression: image+position via paged settings kept after Esc (v9.5 fix),
    SPACE start / ESC cancel, interference increment 87.5 → 100 kept after
    Esc, V theme toggle, settings exit keeps changes.
- v9.5's own jsdom suite re-run against v9.6: **119/119 passed**.
- v9.5 reproduction run (10 paths) documented above: natural/early/Space/E/
  pause saved; Esc-cancel and early End & save lost the score; corrupt
  history broke login; average read 0.00 after a saved game.

## Partials / notes

- Rendered look/feel of Games Played remains Patrick's call (jsdom verifies
  state, text, and navigation, not pixels).
- Cancelled games now appear in Games Played (marked, unscored). If Patrick
  finds that clutter, the records are easy to filter out of the list — but
  keeping them is what makes a lost score impossible to miss.
- If browser storage is completely full, even the slim record cannot save;
  v9.6 warns loudly with the score instead of failing silently, and retries
  on window close. Freeing space (export backup, clear old uploads/archive)
  is still on him.
- Records are per profile in this browser's localStorage, as before: opening
  the file from a different browser/profile (or a location the browser treats
  as a different origin) shows that profile's own history. Full backup
  export/import moves everything, records included.
- Early-end/cancel alerts: finishing or ending early now pops a confirmation
  with the score and "Saved to Games Played (press Y)". If he finds the
  early-end popup annoying it can be dropped, but after a lost score the
  explicit confirmation seemed worth it.
