# Steel Trap v10.12 — Build Log

Date: 2026-12-30. Base: v10.11 (884,100 B). Output: `steel-trap.html`
(928,984 B), single file, offline, zero external references, same
`steeltrap_*` storage keys plus one new key (below), all features
retained. Not pushed to GitHub.

Patrick: "a way for the game to start up exactly where it was if
accidentally closed if they want to start up there. the settings and
time is saved. the score is saved but they can continue if they want
to from where they left off but have a warm up time to get back into
it before it scores them" + "should it have it saved as one game but
still records of pause or closed and then it shows score and mode
scores in both parts?" — yes, exactly that.

## Resume an unfinished session

- **Autosave** to `steeltrap_resume_<user>` on every trial, on
  pause/unpause, on `visibilitychange` hidden, and on
  `beforeunload`/`pagehide`: full settings snapshot, named setup,
  the whole pre-generated stimulus sequence + position in it, score
  logs, evaluated-trial set, reverse-block state, session pools and
  emotional set (so fresh/library/upload stimuli are the *same*
  items, no redraw, no duplicate archive entry), remaining
  trials/time, start timestamp, and challenge / goal /
  Training-Grounds context.
- **Closing no longer writes a Stopped-early record by itself.** It
  saves the unfinished game. (Change from v9.7–v10.11, per this
  request: the record is written when the game is finished, stopped
  explicitly, or discarded at the prompt.)
- **Prompt on login** (and on any attempt to start a new game while
  one is unfinished — never silently overwritten): plain card,
  "Resume session from [date, time]? [mode], trial X of Y, score so
  far % (right/wrong). Part N ended [time] (closed)… Resume /
  Discard and start fresh / Decide later." Never forced. Arrows +
  Enter/Space, Esc = decide later (keeps the saved session; Esc
  never destroys). The prompt's key handler is window-capture in the
  first script so the v10.2 keyboard layer cannot eat Enter/Space
  behind it (found in testing: Enter was activating the highlighted
  Play item; Esc was logging out).
- **Discard** rebuilds the session and runs the one existing finish
  path: a single Stopped-early record, parts included, then the
  saved state is cleared.
- **Warm-up**: resume restores settings/time/score/sequence exactly,
  then replays the trials immediately before the resume point —
  Short N+2 / Standard N+5 (default) / Long N+10, setting
  `cfg-resume-warmup` on the Timing settings page + Full Setup,
  persisted in settings/setups/last-used; the session's saved choice
  wins unless changed after the prompt appears. Banner: "Warm-up —
  not scored · K to go · scoring resumes at trial X of Y", then
  "Scoring resumed". Same stimuli/keys; green/red word feedback once
  the N-back partner is inside the warm-up (press + miss), but
  warm-up never touches score, planned trial count, or remaining
  session time (countdown starts only when scoring resumes).
  Replaying the preceding trials means the first scored trial's
  partner was just seen — continuity is exact, not approximate.
- **Half-seen trial**: the trial on screen at close is never scored
  (no replaying it for points); scoring resumes at the next trial
  boundary. It appears as the last warm-up trial, unscored, and the
  record notes the skipped count.
- Close again during warm-up → same prompt, same resume point.
  Close during the final trial → Resume completes the game.
  Corrupt/invalid saved state → cleared and ignored, normal start,
  never a crash. Storage-full → retry without session pools
  (flagged slim; fresh stimuli may then differ), else the previous
  saved boundary is kept.

## One game, parts

- Every game record now carries `parts[]` (+ `resumed`,
  `resumeCount`, `skippedTrials`, `wallClockSec`), mirrored in
  `detail`. A part ends on **pause (P)**, **window close**, or
  **finish/stop**; unpausing or resuming starts the next part.
  Ordinary pause resumes scoring directly (no warm-up); warm-up only
  follows a close/reload.
- Each part: number, start/stop clock times, duration (existing
  h/m/s readout), trials played/scored, part score % with
  right/wrong, per-mode right/wrong/% with interference % next to
  the modality (same format as combined), warm-up trials noted
  unscored on resumed parts, end reason
  (paused / closed / finished / stopped early).
- Headline/combined score and per-mode totals are the record's
  existing totals (= sum of parts, verified). **Total duration is
  now the sum of parts** — paused/away/warm-up time excluded;
  wall-clock span kept alongside and shown in the detail.
- Games Played (Y) and Scores detail: "Part 1 — 5:02–5:22 PM · …
  ended: closed" with per-mode lines under each part, then
  "Combined: …". Headline shows "2 parts · resumed ×1". Settings
  description notes the resumed session. CSV gains Resumed /
  Resume Count / Parts / Part Summary columns. Old records without
  parts display exactly as before.
- Training Grounds sessions resume too (context saved/restored;
  record still tagged Training, suggestions still flow).

## Validation

- `node --check` clean on all 5 script blocks; zero external refs
  (no http/https, no script src, no link).
- jsdom 99/99, zero page errors (jsdom's unimplemented
  HTMLMediaElement.pause filtered — pre-existing):
  - close → reload (new jsdom, shared localStorage) → prompt with
    correct trial/score/part → resume restores settings/time/score/
    sequence → warm-up unscored (presses don't move score, word
    feedback colors, countdown frozen) → scoring resumes → finish =
    ONE record, 2 parts (closed/finished), per-part + combined +
    per-mode sums exact, duration = sum of parts, state cleared.
  - Discard (incl. Esc decide-later + start-guard + arrow/Enter
    keyboard) → stopped-early record with parts, cleared.
  - Pause part boundary; close during warm-up → resume again →
    3 parts (paused/closed/finished), resume count 2.
  - Corrupt JSON and invalid shape → no prompt, no crash, cleared.
  - Training Grounds resume → Training record, 2 parts.
  - Space start, abort records stopped-early + clears state,
    warm-up setting persists in snapshot.
  - Fresh image/audio source: sequence + pool ids identical after
    resume, no duplicate archive entry. Reverse (crab-back) resume.
    Timed mode: total trials + remaining seconds exact. Old record
    detail unchanged; Games Played opens. Final-trial close.
    Long warm-up = N+10.

## Partials / honest notes

- One scored trial is lost per accidental close (the half-seen one,
  by design). Scored-trials count in the record shows it.
- Reverse-block cut off by a close: a press during warm-up counts
  toward that never-scored block; its log lands in the resumed part.
- Trial on screen at pause evaluates into the next part's log slice
  (presented in the previous part) — boundary attribution only.
- If the window is closed and the player never returns or discards,
  no record exists yet — the unfinished game is saved, awaiting the
  prompt. Explicit stops (Esc/Space/End & save/navigate/logout)
  still record Stopped early immediately, as before.
- Starting Training/a challenge while a resume is pending re-offers
  the prompt; decide first.
- Rendered look/feel of prompt + banner (light/dark) is Patrick's
  play-test call.
