# Steel Trap v9.4 — Build Log

**File:** `steel-trap.html` — 691,512 bytes (v9.3: 678,482). Single file, offline,
same `steeltrap_*` keys, all features retained, increment system functionally
untouched. Not pushed to GitHub.

**Patrick's direction (2026-12-29):**
1. "make steel trap so it isnt ugly. there is some parts of it where exit is
   right next to other words"
2. "i noticed i cant go back to menu i came from when i click on certain
   things like nutrition, make it easy to go back and show the button i need
   to press to go back"

## 1. Visual polish (spacing/typography only)

Root cause of "exit right next to other words": the shortcut list's last entry
(ESC: Exit) sat directly above the Session block with no separation, and the
key column was unaligned (H: / F1: / ESC: colons at different positions).

- **Shortcut list:** aligned bold key column (46px; 36px phone), row padding,
  line-height 1.5, group gaps 13px, and **ESC: Exit / Cancel gets 20px of
  clear air above it** (14px on short windows). Short-window rule
  (max-height 780px) shrinks the list before it can ever reach the Session
  block.
- **Play chrome:** title/stats/session/thresholds/prompt moved to consistent
  34px edge margins, line-height 1.65–1.7, prompt padded; logo breathing
  room. Nothing crowds the grid.
- **In-session:** match labels gap 20px, padding 10×14px — clear separation.
- **Paged settings:** title margin 54px, rows line-height 1.95 with padding,
  colon column gap 16px, value column min 132px, head/note spacing, footer
  margin 62px, Previous/Next buttons padded 9×18px.
- **Feature screens** (Library/Brain/Goals/Setup/Nutrition/etc.): consistent
  heading hierarchy and margins, paragraph line-height 1.65, config rows
  13px apart, table cells 8×11px, buttons/inputs padded, panels padded.
  Saved Setups overlay and Stimulus Library padded to match. Auth screen
  padded.
- **Phone (≤820px):** title and blue prompt wrap instead of clipping
  (previously nowrap could overflow 390px), shortcut list shrinks with
  aligned keys, back bar wraps, list rows keep value column readable.
- Light and dark themes both use the same spacing (CSS variables unchanged).

## 2. Back navigation (true back-stack)

- **Every non-Play screen** shows a plain **"← Back (Esc)"** button top-left
  (large tap target) plus a breadcrumb, e.g. "Other screens › Nutrition".
  Covers Nutrition, Library, Brain, Goals, Setup, Profile, Challenges,
  Controls, Scores, Transfer, Stimulus Library, Saved Setups, Help, Other
  Screens, Emotional, Frequency, and all paged settings.
- **Esc and the Back button both pop a real navigation stack:** Nutrition
  opened from Other Screens returns to Other Screens; Library opened from
  Play returns to Play; deeper chains unwind one screen at a time.
  `switchNav` is wrapped so menu rows, keyboard shortcuts, and legacy
  buttons all record their origin.
- **Paged settings:** Esc keeps discard semantics and returns to the
  originating screen; Enter applies and returns. Footer now reads
  "Esc: back (discard)   Space: modify option   Enter: apply & back".
- Stimulus Library's own back link relabeled "← Back (Esc)" and uses the
  stack. Saved Setups T-toggle-off also goes back. ESC: Exit on Play still
  logs out (with confirm) only when there's nowhere to go back to.
- Back bar hidden on Play and during sessions (ESC: Cancel unchanged there).

## Validation

- `node --check` on extracted JS: clean.
- Greps: no fluke-odds/g-Rating UI text (pre-existing internal element ids
  only; visible labels remain "Session Load Index" / "Load Index").
- jsdom suite **37/37 passed, zero page errors**: ESC separation margin and
  aligned key column computed styles; Other Screens → Nutrition → Esc back
  to Other Screens → Back button to Play; Library from Play → Back to Play;
  Brain/Goals/Setup via Other with Esc unwind; Stimulus Library and Saved
  Setups Esc back; Help Esc back; settings footer wording; increment
  stepping 87.5 → 100 then Esc discard restores 87.5; theme toggle; SPACE
  start → back bar hidden in session → ESC cancel.

## Named partials

- Rendered look remains Patrick's call — no headless browser here; spacing
  verified via computed styles and layout reasoning at desktop/phone widths,
  not screenshots. Invite a screenshot of any still-ugly spot.
- Breadcrumb shows origin › current (one level), not the full chain.
- v9.3 partials carried unchanged.
