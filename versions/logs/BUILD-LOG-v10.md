# Steel Trap v10 — Full-Screen Audit + Empty-Spot Fixes

Built from `build-v9.9/steel-trap.html`. Single file, offline, same
`steeltrap_*` keys, all features retained. Not pushed to GitHub.

Patrick (2026-12-30): "i noticed that there is nothing when i click on
nutrition. there are also empty spots when i click on certain things.
fix that. is there anything i am overlooking in steel trap?"

## Root causes found (reproduced/audited in jsdom, fresh + seeded user)

Nutrition's content existed and rendered in the DOM — it *looked*
empty in the browser for compounding reasons:

1. **Scroll position retained across screens.** Nothing reset scroll
   on navigation. Scroll down a long screen (Setup/Library), click a
   short one (Nutrition), and the viewport sits past its content:
   blank white. This is the main "nothing there" / "empty spots" bug.
2. **272px empty left gutter** on every section screen, reserved for
   a shortcut list that only exists on the Play screen — a big empty
   column pushing content right and narrow.
3. **Data-dependent containers rendered literally empty** with no
   message (Nutrition per-area breakdown with no session, anatomy
   notes, challenges lists, goals preview, transfer areas, etc.).
4. **Pale inline `summary` colors** (Nutrition per-area breakdown,
   brain "what helps" details) near-invisible on the light theme.
5. **Stale Setup-screen directions**: "Stimulus Library at the bottom
   of the Play Arena" / "Saved setups bar above the Play arena" no
   longer exist there; the Stimulus Library button actually landed on
   Controls with the library nowhere (`goToStimulusLibrary` scrolled
   to a container hidden inside the arena).

## Fixes

- Every screen change (sections, paged lists, Games Played, Training
  Grounds, Saved Setups, Stimulus Library) starts scrolled to top.
- Section screens use full plain page width (36px side padding).
- `summary`/`details` text forced to theme foreground.
- Nutrition never blank: with no session logged it shows general
  guidance scaled to a typical session, labeled as such, plus a
  per-area breakdown empty-state explaining how it fills. With a
  session, unchanged (scaled to latest session; guidance, not
  prescriptions; safety notes retained).
- Empty-state layer: known data-dependent containers show a clear
  message + the action that fills them instead of blankness.
- Setup buttons fixed: "OPEN STIMULUS LIBRARY" opens the Stimulus
  Library screen; "OPEN SAVED SETUPS" opens Saved Setups; stale
  direction text corrected.

## Screen audit table

| Screen | Was | Fix / verdict |
|---|---|---|
| Play (arena) | OK | — |
| Paged settings (8: Game Type, Timing, Images, Sounds, Interference, Emotional, Frequency, Setups/Appearance) | OK, all rows render | scroll-to-top on open |
| Help / Other Screens menus | OK | scroll-to-top |
| Games Played (Y) | OK, empty-state text present | scroll-to-top |
| Scores / Daily Progress | OK (v9.7 nesting fix holds) | scroll reset; empty-state guard |
| Training Grounds (R) | OK | scroll-to-top |
| Saved Setups (T) | OK; Setup-screen button landed on Play with nothing open | button now opens overlay |
| Stimulus Library | OK via Other Screens; Setup button landed on Controls, library hidden | button path fixed |
| Library & Uploads | OK, uploads present | empty-state guard |
| Full Setup | 272px empty gutter; stale directions | width + text/buttons fixed |
| Brain Profile | empty gutter; hidden-until-used blocks (intentional) | width fixed |
| Goals | empty gutter; curriculum preview blank until type picked | width + empty-state |
| Challenges | empty gutter; lists had terse empty text | width + clearer empty-states |
| Controls / key bindings | OK | width fixed |
| Brain Anatomy | empty gutter; rule-note blank until region picked; pale summary | width + empty-state + contrast |
| Nutrition | looked blank: scroll retention + gutter + blank breakdown + pale summaries; no-session placeholders ("--") | all fixed; general guidance when no session |
| Transfer Tests | empty gutter; test areas blank until started | width + empty-states |
| Emotional / Frequency (paged) | OK | — |
| Auth / login | OK | — |

Keyboard navigation and back-stack (Esc / ← Back) verified on section
screens, lists, history, training.

## Validation

- `node --check` clean on all 5 script blocks; zero external refs.
- jsdom audit, fresh user + seeded record: every section visible and
  non-empty, no visible empty containers; all 8 paged settings, Help,
  Other, Games Played, Training Grounds, Saved Setups, Stimulus
  Library open with content.
- Assertion suite 33/33: sections, Nutrition fresh guidance, scroll
  reset, Esc back-stack, session start → exit-early record saved,
  history/training/keybind rows, Stimulus Library button path.
  (4 jsdom "HTMLMediaElement.pause not implemented" notices are
  harness noise, pre-existing, not page errors.)
- Rendered look/feel remains Patrick's play-test call — jsdom cannot
  see pixels; the scroll/gutter causes are layout-level and fixed
  structurally.

## Gaps a picky owner should know (not built in this pass)

- **Adaptive Mode 2** (mid-session pause-and-choose with 10-second
  score protection + warm-up ramp) — designed with Patrick, not built.
- **Tutorial/walkthrough** — designed (90-second learn-by-doing),
  not built; Help page text only.
- **Audio channels 3–6** are manual-play only: not in Training
  Grounds modality picker, and archive stores channel-1 set
  (3–6 fresh seeds marked used, not separately archived).
- **Phone layout** unverified on Patrick's Motorola; responsive CSS
  exists but no on-device test.
- **GitHub pushes (v5–v10) and hosting/shareable links** pending
  Patrick's go; friend's iPhone needs a link, not a file.
- **Backup reminder**: records/setups/libraries live in this
  browser/profile/file copy — export backup before switching files
  or devices; no automatic reminder exists yet.
- Kids' version / Kingdom Chess kids' skin: strategy agreed,
  deliberately sequenced after adult products sell.
