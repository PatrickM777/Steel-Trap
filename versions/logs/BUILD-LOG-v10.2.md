# Steel Trap v10.2 — Space always begins the session

Patrick (2026-12-30): "when i press space to begin nbacking, it takes me to
another screen and doesnt let me play. fix that."

Built from build-v10.1 (841,972 B) → build-v10.2/steel-trap.html
(843,006 B), single file, offline, same `steeltrap_*` keys, all features
retained. Not pushed to GitHub.

## Root cause (reproduced in jsdom on v10.1, 20/23)

The v9.7 keyboard layer had the rule "Space on Play starts the session
*unless* Patrick has explicitly arrowed to a shortcut first," tracked by
an `explicit` flag. Two ways it broke in practice:

1. **Click history leaked.** Clicking any Play shortcut set
   `explicit = true` (click-syncs-selection) and navigated. The flag was
   only reset when the layer's interval noticed a screen change — but
   the interval skips paged settings, so returning to Play via Esc
   looked like "same screen as before" and the flag (and the clicked
   shortcut as selection) survived. Pressing Space then re-activated
   that shortcut: click C → Esc → Space re-opened Choose Game Type
   instead of starting. Exactly Patrick's "takes me to another screen."
2. **Arrow + Space activated the shortcut** (e.g. F1 Decrease N-Back
   changed Dual 2-Back to Dual 1-Back) instead of starting.

## Fix

- **Space on the Play screen ALWAYS begins the session**, Brain
  Workshop style — regardless of keyboard selection, hover, click
  history, or focus. The `explicit` exception is deleted for Space.
- **Enter activates the highlighted shortcut** on Play (and the
  highlighted item everywhere else). Arrows still navigate, mouse
  clicks and letter shortcuts unchanged.
- Space keeps its other jobs where they belong, via the existing
  guards/screen signatures: paged settings (Space modifies option),
  Games Played (Space expands a game), Training Grounds and its
  placement/suggestion panel (Space activates the selected row),
  Saved Setups / Stimulus Library (Space activates), typing in a
  text field (types a space), key-capture prompt (binds the key).
- Held-key repeats ignored on the start path (both the keyboard layer
  and the legacy start binding), so holding Space cannot
  start-then-abort. A single Space press during a session still
  ends/aborts as before; Esc-cancel unchanged.

## Validation

- `node --check` clean on all 5 script blocks; zero external refs.
- jsdom suite, fresh instance per scenario, **23/23 passed, zero page
  errors**: fresh Play Space starts; Esc cancel → Space starts again;
  arrow + Space starts (N unchanged); click shortcut → Esc back →
  Space starts (settings do not re-open); hover + Space starts;
  Enter activates highlighted shortcut; settings Space modifies the
  option (Use position Yes→No); Games Played Space expands the record
  and does not start, Esc back → Space starts; Space while typing in
  an input does not start; Training Grounds Space does not start a
  manual session behind it.
- Same suite on v10.1: 20/23 — the 3 failures are the bug above.

## Partials

Rendered feel is Patrick's play-test call. Enter on a fresh Play screen
now activates the seeded highlighted shortcut (Help) — that is the
"Enter = select highlighted" rule working as specified; Space is the
start key.
