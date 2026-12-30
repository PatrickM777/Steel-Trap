# Steel Trap v9 (Iteration 8) — Brain Workshop Layout Rebuild

Date: 2026-12-28. Base: build-v8.1/steel-trap.html (608,841 B). Output: build-v9/steel-trap.html.
Not pushed to GitHub (Patrick approves pushes separately).

## Why
Patrick: v7/v8.1 still doesn't feel like Brain Workshop. He supplied 5 screenshots of
Brain Workshop 4.8.4 (his own setup: Position+Image, Manual mode) and clarified:
"The main thing I want about Brain Workshop is the LAYOUT. You can make it dark like
you did, but also make it so I can switch between light and dark, so I can have one
more like Brain Workshop." Own Steel Trap logo; clean; not an exact copy.

## Layout (from screenshots)
- Mostly empty screen. No panels/cards/borders/tabs visible on the Play screen.
- Thin-line 3x3 grid centered (two vertical + two horizontal light-gray lines, no
  cell boxes/fills), huge margins. Center cell: Steel Trap logo when idle
  ("Steel" / trap line-icon SVG / "Trap", plain bold), "+" crosshair in session.
- Top-center: large plain title, e.g. "Manual mode: Position, Image 3-Back"
  ("Standard mode:" when Adaptive N is on).
- Top-left: small plain shortcut list, one per line, clickable:
  H Help, F1/F2 N-Back, F3/F4 Trials, F5/F6 Speed, C Choose Game Type,
  S Select Sounds, I Select Images, E Emotional Impact, Q Frequency Layer,
  M Manual/Standard, L Library & Uploads, T Saved Setups, G Progress/Scores,
  V Light/Dark, O Other Screens, ESC Exit.
- Top-right: small stats (time done today / last 24h, sessions, average N,
  "Today's Last 20:" recent lines, green >=80%, red <50%).
- Bottom-left: "Session: / X.XX sec/trial / A+B trials / N seconds".
- Bottom-center: large bold blue "Press SPACE to begin session #N: <mode>".
  Session # = today's completed sessions + 1. Clickable/tappable (phone).
- In-session: near-empty. Title top-center, "N remaining" bold top-right,
  P/F8/ESC hints top-left, thin-line grid + crosshair, match hints bottom
  corners adapted to active modalities, plain text match buttons bottom-center
  (touch), frequency live bar only if layer on.
- Settings: full-screen plain monospace list screens ("Choose your game mode"
  style): bold centered title, option left, ":" + right-aligned value, colored
  arrow cursor, Up/Down + Space modify + Enter apply + Esc cancel, footer hint,
  mode name large at bottom. Screens: Game Type (C), Sounds (S), Images (I),
  Emotional (E), Frequency (Q), Help (H), Other Screens (O). Rows bind to the
  real cfg-* inputs (single config state preserved); click/tap rows too.
  Remaining feature screens (Library, Profile, Goals, Challenges, Controls,
  Brain, Scores, Nutrition, Transfer, Setup) keep their UIs, restyled plain
  white/black (or dark), reached via shortcut list / O menu. No feature dropped.

## Theme
- Light (default first run): white bg, black text, #bbb grid lines, blue prompt.
- Dark: same layout, #101010 bg, light text, muted grid lines, lighter blue prompt.
- V key + settings row; persists per user (steeltrap_theme_<user>), included in
  getFormSettingsObject (so last-used + saved setups + snapshots carry it);
  v8.1 setups without a theme field load unchanged.

## Keyboard
SPACE begin/end (existing bind), F1/F2 N, F3/F4 trials, F5/F6 speed (interval
-/+ 0.25s... note: BW F5 decrease speed = slower = interval up; F6 faster =
interval down), C/S/I/E/Q/H/O list screens, M manual/standard (Adaptive N
toggle), L library, T setups, G scores, V theme, P pause/unpause (new: clears
trial timers, resume restarts interval), F8 hide/reveal chrome text, ESC
cancel session / close screen / exit to logout confirm on home.
Guards: no shortcuts while typing, rebind capture, or auth screen; match keys
unchanged; letter shortcuts only when not running (except P/F8/ESC).

## Retention
Every v8.1 feature, same steeltrap_* keys, data carries over. Honest labels,
Adaptive N opt-in default OFF. Implementation: CSS override layer + injected
BW chrome/list-screen JS appended to the v8.1 file; core game code untouched
except wrapped settings-object functions for theme persistence.

## Validation
node --check on extracted script; forbidden-claim greps; jsdom suite (zero page
errors): login, chrome present, space begins session, F1/F2 change N, C opens
game-type list, arrows/space/enter modify+apply, theme toggle+persist, v8.1
data carry-over, session flow to results. DOM/CSS checks for white bg + grid
lines (no headless browser available for screenshots — stated plainly).
