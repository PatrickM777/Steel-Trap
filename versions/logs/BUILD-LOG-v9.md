# Steel Trap v9 (Iteration 8) — Build Log

Base: build-v8.1/steel-trap.html (608,841 B)
Output: build-v9/steel-trap.html (**653,269 B**), single file, offline.
Spec: ../ITERATION-8-SPEC.md. Not pushed to GitHub.

## What changed
Visual/layout rebuild to Patrick's Brain Workshop screenshots + his two
clarifications (layout is the priority; Light/Dark switch; paged settings).
Implementation is a CSS override layer + an injected layout JS layer appended
to v8.1; core game code untouched except wrapped getFormSettingsObject /
applySettingsObject so theme persists in settings objects. Same steeltrap_*
keys; v8.1 data/setups carry over (setups without a theme field load unchanged).

### Screenshot elements matched
- White background, black text, enormous empty space; no panels/cards/tabs on
  Play screen (top bar, nav tabs, preset bar, HUD, config grid hidden there).
- 3x3 grid = thin light-gray lines only (cell borders, no boxes/fills),
  centered, huge margins. Center cell: Steel Trap's own logo idle
  ("Steel" / bear-trap line SVG / "Trap"), "+" crosshair in session.
  Position stimulus = light-gray square inside the cell.
- Top-center large title "Manual mode: Position, Image 3-Back"
  ("Standard mode:" when Adaptive N on — M toggles, opt-in as before).
- Top-left small shortcut list (clickable): H, F1–F6, C, S, I, E, Q, M, L, T,
  G, V, O, ESC. All implemented as real keyboard shortcuts.
- Top-right stats: time done today / last 24h, session counts, average N
  today, "Today's Last 20:" with green (>=80%) / red (<50%) lines.
- Bottom-left "Session: / X.XX sec/trial / A+B trials / N seconds";
  bottom-right thresholds (>=80% raise, <50% lower, as in screenshot).
- Bottom-center large bold blue "Press SPACE to begin session #N: <mode>"
  (N = today's sessions + 1); clickable/tappable for phone.
- In-session near-empty: title, bold "N remaining" top-right, P/F8/ESC hints
  top-left, thin-line grid + crosshair, match hints bottom corners adapted to
  active modalities, plain-text match buttons bottom-center (touch), frequency
  live bar only when the layer is on. P = pause/unpause (new; clears trial
  timers, resume restarts the trial interval), F8 hide/reveal text,
  ESC cancel session.
- Settings = paged monospace list screens, Brain Workshop style: bold centered
  title, option left, ":" + right-aligned value, blue arrow cursor,
  Up/Down, Space modify, Left/Right adjust, Enter apply, Esc cancel, footer
  hints, mode name large at bottom. 8 short screens (Game Type, Timing &
  Trials, Images, Sounds, Interference & Distractors, Emotional Impact,
  Frequency Layer, Setups & Appearance) with "Settings screen X of 8",
  Tab/PageDown next, Shift+Tab/PageUp previous, plus Previous/Next buttons
  for touch; click row to select, click again to modify. Rows bind to the real
  cfg-* inputs — one config state, last-used auto-save unchanged.
  Help (H) and Other Screens (O) use the same list style; O reaches every
  remaining section (Profile, Goals, Challenges, Controls, Brain, Scores,
  Nutrition, Transfer, full Setup, Library, logout). T opens saved setups
  (name + description) as a plain overlay. Feature sections restyled plain
  (white/black or dark), no dark panels.

### Theme
Light default on first v9 run (the screenshots). V toggles Dark = identical
layout, dark background, light text, muted grid lines, lighter blue prompt.
Persists per user (steeltrap_theme_<user>) and inside settings objects, so
last-used restore and saved setups carry their theme.

## Validation
- node --check on extracted script: clean.
- Forbidden-claim greps: "g-rating" only as pre-existing internal element ids
  (UI says Session Load Index); no fluke odds; no efficacy claims added.
- jsdom suite (stubbed AudioContext/canvas/speech/crypto): **68/68 passed,
  zero page errors** — login, chrome (title/keys/stats/session/prompt/logo),
  F1–F6, C/S/I/E/Q/H/O screens, arrows+Space modify, Tab/PageDown paging +
  Shift+Tab back + page indicator, Enter apply, Esc close, M manual/standard,
  V theme toggle + persistence + settings-object carry, v8.1 settings without
  theme load, T setups overlay, SPACE begins, remaining count, P pause/resume,
  full fast session to saved record, prompt increments to session #2, ESC
  cancels, all 11 sections render, saved setup round-trip restores its theme.
- No headless browser in this environment, so no screenshot render-check;
  layout verified via DOM/CSS assertions (white bg variable, grid line rules,
  chrome text/placement classes) instead. Patrick's eyes are the render check.

## Named partials
- Feature sections (Library, Brain Profile/Anatomy, Goals, etc.) keep their
  existing functional UIs restyled plain; they are not rebuilt as monospace
  list screens (settings are; content screens aren't settings).
- Pause restarts the current trial interval on resume rather than resuming
  mid-interval; countdown likewise resumes from the paused second.
- Letter shortcuts supersede two legacy arena binds while idle (H = Help
  instead of live-stats toggle; S/I/E/etc. open settings). Match keys and
  SPACE are unchanged; rebindable binds still work in session. F-keys may be
  intercepted by some browsers/OS (F1 help, F5 reload) — preventDefault is
  applied; the shortcut list is also clickable.
- Stats "Average N today" replaces Brain Workshop's PINB average (honest
  equivalent from Steel Trap records); Last-20 codes use modality initials.
- v8.1 partials carried unchanged (block-face image clipping, rotation not on
  block faces, finite fresh pools announced, prompt() rename dialogs, etc.).
