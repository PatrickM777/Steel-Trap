# Steel Trap v10.1 — Build Log

Base: v10 (834,749 B) → v10.1 (841,972 B), single file, offline,
same `steeltrap_*` keys, all features retained. Not pushed to GitHub.

Two Patrick reports (2026-12-30):
1. "escape exit is still next to other words. fix that."
2. "i can't pick key on keyboard for the different modes yet. change that"

## 1. ESC Exit separation

Root cause: v9.4 gave ESC 20px above it, but the short-window
(max-height:780px) and narrow-window (max-width:820px) rules shrank
that to 14px/15px — the gap collapsed first, exactly backwards.
Computed on v10 at a 768px-tall viewport: margin-top 14px,
padding 1.5px, no rule, key column 46px.

Fix — ESC Exit / Cancel Session now sits in its own zone:
- Faint rule above it, **48px** clear air above (was 20), **12px**
  padding top/bottom inside the zone (was 2.5), key column widened
  46px → **58px** so "ESC:" never touches "Exit", label offset 4px.
- Short windows compress row padding/gaps/font instead of the ESC
  gap: margin stays **44px** (max-height:780px), **40px** narrow.
  The separation is the last thing allowed to shrink.
- Row/gap tightening elsewhere compensates total list height.

Audit of every other Exit/Esc/Back label, same generous spacing:
- Back bar: gap 16px → **28px**, button padding 10×18 → **12×22**
  (narrow: gap 18px, padding 11×18).
- Settings footer ("Esc: back (changes kept) …"): margin-top
  62px → **72px**, line-height 1.9, separators doubled.
- Stimulus Library "← Back (Esc)": own zone, padding 10px,
  margin-bottom 30px.
- "Exit zoom [Esc]": padding 4×12 → **10×18**, margin 12px.
- In-session "End & save score": padding 10×16.

Verified computed (jsdom, 768px viewport = short-window rules):
ESC margin-top **44px**, padding **10px** top/bottom (48/12 at full
height), border-top 1px solid, key column 58px; back-bar gap 28px,
button padding 12×22; footer margin-top 72px.

## 2. Key picking that actually works

Reproduced every path in jsdom on v10.1-pre-fix. Click/Space on a
key row and Controls "Change key" did capture — but:
- **Enter on a key row left settings entirely** (Enter = back),
  so keyboard users pressing Enter never captured anything.
- **Clicking the "Key: X" shown next to a modality toggled the
  modality** instead of picking its key — the most natural click.
- The only "press a key…" sign was small text in the far-right
  value column — easy to miss, so capture looked like nothing
  happened.

Fix — simplest robust UX:
- **Big center prompt** on every capture path (Game Type, Controls
  Change/Add): "Press a key for Image Match", "Esc cancels. Or
  click the box and type the key you want.", a type-the-key input
  (fallback if capture ever fails), and a Cancel button.
- **Enter or Space** on a modality row or its key row starts
  capture; **clicking the "Key: [ X ]" value** next to a modality
  starts capture (clicking the modality name still toggles it).
- Key rows relabeled: "Pick image key — click here, then press key
  (Right: add, Left: remove)" with bracketed value "[ S ]".
- Capture still intercepts before global shortcuts (letter
  shortcuts never fire while picking); reserved-key warning and
  conflict Replace/Keep-both/Cancel dialogs unchanged; modifier
  keys alone never bind; Enter/Tab inside the type box don't bind
  themselves. Multiple keys add (Right) / remove (Left) unchanged.
- Binding shows immediately in the row, in-session match labels
  update, persists per profile in localStorage + setups/last-used.

One bug caught by validation: the prompt's input/cancel wiring ran
before the overlay HTML existed (overlay sits after the main
script) — now wired lazily on first show.

## Validation

- All 5 script blocks parse clean (node), zero external refs.
- jsdom suite 1 (spacing/navigation): **12/12** — ESC computed
  spacing, back bar, footer, C opens settings, Esc returns,
  Nutrition visible/non-empty, zero page errors.
- jsdom suite 2 (key picking): **18/18** — click+K (conflict
  replace), row shows [ K ], Enter+U, Space+Esc-cancel, Right-add
  U,O, Left-remove, click-Key-value capture without toggling,
  type-in-box fallback binds X, Controls Change+Z, match label
  "Z: image", session runs with new key, localStorage persistence,
  zero page errors.

## Partials

Rendered look/feel is Patrick's play-test call (jsdom verifies
computed spacing and flows, not pixels). GitHub push still pending
his live approval of the card; v10.1 not included in the staged
versions snapshot yet.
