# Steel Trap v10.6 — Build Log

**Date:** 2026-12-30
**File:** `steel-trap.html` — 854,082 bytes (v10.5: 850,702), single file, offline, zero external references, same `steeltrap_*` storage keys, all features retained. Not pushed to GitHub.

## Patrick's request

> "i notice that the time is capped when i try to increase. make it so time is not capped and i can increase as many seconds as i like. also make it so it shows seconds but also shows minutes and also shows hours when it comes to session time. make this look clean"

Clarified: "i want it to show seconds readout, plus minutes readout, plus hour readout" — all three together, always.

## Caps removed

Old caps found and removed everywhere session time is set:

| Control | Old cap | Now |
|---|---|---|
| Speed / interval (Play F5/F6, paged settings, full Setup, Setup screen, start logic) | 30.0 sec/trial | No practical cap (7-day technical ceiling so browser timers stay sane) |
| Total trials (F3/F4, settings, start logic) | 500 | No practical cap (1,000,000 technical ceiling) |
| Timed duration minutes (typed + M.SS text) | 1,440 min | No practical cap (43,200 min = 30 days technical ceiling) |
| Flash duration | 5.0 sec | No practical cap (7-day technical ceiling) |
| Anatomy interval input | 30 sec | Same uncapped range |

- F5/F6 still step 0.10 sec; **Shift+F5/F6 steps 10 sec**. F3/F4 step 5 trials; **Shift+F3/F4 steps 100**. Shift-clicking the shortcut rows does the same.
- Sliders are now labeled quick-sets ("type above for more") — typing always wins and is never overwritten by a slider's range.
- Labels say "no cap" so it's visible in the UI.
- Uncapped values persist in setups and last-used settings; old setups load unchanged; huge values (interval 9,999 sec, 99,999 trials, flash 5,000 sec) round-trip verified.

## All-three readout

Session time now always shows hours + minutes + seconds together, one clean aligned format everywhere:

`0 hr · 0 min · 45 sec` · `0 hr · 1 min · 30 sec` · `1 hr · 1 min · 1 sec` · `24 hr · 0 min · 0 sec`

Applied to:

- **Play screen** session block: `Session time: 0 hr · 1 min · 0 sec` (timed mode uses the typed duration; trials mode uses trials × speed)
- **In-session** remaining (top right, trials + time readout) and HUD Time Remaining
- **Paged Timing settings**: live `Session time:` note; duration row shows the readout; speed/flash keep precise seconds with the readout added from a minute up (`90.00 sec (0 hr · 1 min · 30 sec)`)
- **Config summary** line (`Session time: …`)
- **Records**: Games Played / Scores headline and detail, settings description (`session time 24 hr · 0 min · 0 sec`), Scores table Duration column, CSV duration h/m/s — all via the one `formatDurationHMS`
- **Play stats** done-today / last-24-hours totals
- **Nutrition** session-length line

Speed stays precise (`2.50 sec/trial`, 0.10 steps) as before.

## Validation

- All 5 script blocks parse clean (`node --check` equivalent); zero external references.
- jsdom suite **33/33, zero page errors**: format at 0/45/90/3661/86400 sec; F5 from 29.9 past the old 30 cap repeatedly to 32.1, Shift+F5 to 42.1, F6 back; F4 past old 500 to 505, Shift+F4 to 605; settings object + last-used persistence of uncapped values; Play readout at 45/90/3661 sec; timed 1,500 min (past old 1,440 cap) kept, trials recalculated, `25 hr · 0 min · 0 sec` readout; paged Timing page readout/no-cap labels/speed readout; huge setup object loads; session runs at 3,600 sec/trial with `24 hr · 0 min · 0 sec` remaining, Esc saves record with all-three duration, uncapped speed, and session-time settings description.

## Partials

- Exact readout spacing/feel on Patrick's screen is his play-test call.
- Technical ceilings remain (7 days per trial/flash, 30 days typed duration, 1,000,000 trials) purely so browser timers/memory stay sane — unreachable in normal use, and the UI presents time as uncapped because for any human session it is.
- Training Grounds tier steps and live-adaptive adjustments keep their designed bounds (that's the training design, not a time cap).
