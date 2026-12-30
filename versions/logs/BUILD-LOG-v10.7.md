# Steel Trap v10.7 — Build Log

Date: 2026-12-30
Base: v10.6 (854,082 B) → v10.7 (857,162 B), single file, offline, zero
external references, same `steeltrap_*` keys, all features retained.
Not pushed to GitHub.

## Patrick's clarification (2026-12-30)

> "if i have it for 65 seconds, it shows 65 seconds, 1 minute 5 seconds,
> 0 hours whatever tiny amount that is of an hour so 0.00011 as an
> example. if it was 10,800 seconds. it would show as 10,800 seconds,
> 180 minutes, 3 hours"
>
> "make it clean and look good"

## Change: three TOTAL readouts of the same duration

v10.6 showed one duration split into components (`0 hr · 1 min · 5 sec`).
v10.7 shows the same duration three ways, as totals, cleanly together:

- **Total seconds**, thousands separator: `65 seconds`, `10,800 seconds`
- **Total minutes**: remainder seconds shown when not whole
  (`1 min 5 sec`), plain total when whole (`180 minutes`)
- **Total hours as a decimal**, exact value, up to 4 decimal places,
  trailing zeros trimmed: 65 sec = `0.0181 hours`, 10,800 sec = `3 hours`

Examples, exactly as specified:

- `65 seconds · 1 min 5 sec · 0.0181 hours`
- `10,800 seconds · 180 minutes · 3 hours`
- `45 seconds · 0 min 45 sec · 0.0125 hours`
- `3,661 seconds · 61 min 1 sec · 1.0169 hours`

Singular forms handled (`1 second`, `1 minute`, `1 hour`). Both
formatters (`formatDurationHMS`, `fmtDur`) produce identical output, so
the readout is consistent everywhere v10.6 showed it: Play session block,
in-session remaining + HUD Time Remaining, paged Timing settings, config
summary, Games Played / Scores records (headline, detail, settings
description, Duration column), CSV export, done-today / last-24-hours
stats, Nutrition session line. CSV now recomputes from stored
`durationSec` so older records also export in the new readout. Uncapped
time from v10.6 fully retained.

## Clean typography

- Tabular numerals (`font-variant-numeric: tabular-nums`) on every
  readout surface — digits align and don't jitter as time counts.
- Readout values semibold with generous line-height (1.5–1.65) and
  slight letter-spacing; session block puts the readout on its own line
  under "Session time:" so nothing crowds.
- Containers capped with `max-width` + `overflow-wrap` so long readouts
  (huge uncapped durations) wrap cleanly instead of crowding the grid;
  phone width (≤820px) gets 92–94vw caps and a slightly smaller
  in-session remaining readout.
- Colors inherit the theme — readable in light and dark; plain Brain
  Workshop aesthetic, no boxes or decoration added.

## Validation

- All 5 script blocks parse clean; zero external references; no
  old-format (`hr ·`) strings remain.
- jsdom formatter suite 16/16: 65s and 10,800s exactly as Patrick
  specified; 45s, 3,661s, 0, 1s, 60s, 3,600s, 86,400s, 2,592,000s
  (30 days), 100,000s; HUD initial text; CSS presence.
- jsdom live-UI suite 10/10, zero page errors: login, Play readout at
  65s and 10,800s with readout span, F5 past old 30s cap (uncapped
  retained), paged Timing readout, Space-start session remaining
  (`260 seconds · 4 min 20 sec · 0.0722 hours`), Esc record, stats
  readout, Games Played readout.

## Partials

- Rendered look on Patrick's screen (exact weight/spacing feel) is his
  play-test call.
- Speed stays precise (`2.50 sec/trial`); a speed of a minute or more
  still appends the three-total readout in Timing settings.
