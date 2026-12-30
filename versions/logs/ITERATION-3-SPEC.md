# Steel Trap — Iteration 3 spec (Patrick, direct to Muse, 2026-11-11 ~12:40 CST)

Base: v3 (`~/workspace/steel-trap/build-v3/steel-trap.html`, GitHub branch `iteration-2-v3`).
Patrick's message ended mid-sentence ("i also want the…") — the remainder is pending;
proceed with the items below and fold the rest in when he sends it.

## A. Dedicated Setup screen (Brain Workshop-style)
- A separate, clearly-labeled place to click into for setting up ALL settings, the way
  Brain Workshop separates its settings from the play screen.
- Minutes are input there. One shared configuration state: whatever is entered in the
  Setup screen is what the play area shows and uses (and live changes in the arena
  reflect back). No divergent duplicate configs.

## B. Brain look: SPECT scan aesthetic
- The brain (anatomy + profile) should LOOK like a brain the way a SPECT scan picture
  looks: dark background, thermal/rainbow heat palette (deep blue → green → yellow →
  orange → red/white-hot), soft glowing rendering, scan-like feel — while keeping all
  interactions (rotate between views, zoom, peel, callouts, clickable regions).

## C. Profile: per-area performance tiers + population comparison
- In the user profile, targeted brain areas are colored by estimated performance level
  on an open-ended tier scale (progress must remain visible well past "normal" into
  well past "superior" — no hard cap that flattens top-end progress):
  Below Average → Average → Above Average → Slightly Superior → Superior →
  Gifted Range → Savant (top, playful ceiling label).
- Basis (must be labeled in the UI as an ESTIMATE from training metrics, not a clinical
  measurement): highest N per contributing modality, accuracy/d′, interference level
  handled, consistency/volume, anchored against typical n-back performance (typical
  untrained adults ≈ dual 2-back; trained users reach higher).
- Mode isolation: clicking one mode filters to that mode's areas/progress; the user can
  also select MULTIPLE modes to see all progress combined.
## D. Arithmetic n-back (added 2026-11-11 ~12:44 CST)
- A 9th tracked modality: arithmetic problems as stimuli; the tracked value is the
  RESULT; match when the current result equals the result N back. Lures from N±1
  results and same-operand/different-operation foils. Own button, stats, CSV, HUD,
  Setup toggle, brain weights (intraparietal, dlPFC, inferior parietal).

## E. Reverse n-back — DEFINITION CORRECTED by Patrick (2026-11-11 ~12:44 CST)
- Patrick's actual meaning: you receive a run of N stimuli (hear N audio / see N
  positions / etc.), then a following run; you reverse the first run in your mind and
  judge whether the second run matches the first run in reverse order.
- Implementation: block-reversal matching (blocks of length N; second block is the
  exact reverse = target, or a foil; respond during the second block; scored at
  block end). This REPLACES the "match N trials ahead" definition shipped in v3.
- The reverse setting must also show on the brain: toggling reverse in the anatomy
  preview changes the activation coloring (added parietal/precuneus/dlPFC/hippocampal
  emphasis for mental reversal + sequence order).

## G. Mirror-match option (added 2026-11-11 ~12:49 CST, Patrick confirmed via option tap)
- A third matching rule: a hit = the current stimulus is the MIRROR IMAGE (left–right
  flip) of the stimulus N back; the player mentally flips each item to compare.
- Applies where mirroring is meaningful: position (cell mirrored across the grid's
  vertical axis), image, rotation shapes, spatial 3D objects (where it inverts the
  usual rule — mirrored becomes the hit, identical becomes the lure). Not applicable
  to audio/color/relational/arithmetic.
- Mutually exclusive with reverse-blocks (alternative rules); brain preview shows
  added parietal/precuneus/dlPFC emphasis when on; flag saved in the settings snapshot.

## H. Audio sound sets + similarity interference (added 2026-11-11 ~12:51 CST)
- The audio stream gets selectable sound sets: Letters (existing), Instruments
  (synthesized timbres), Nature & Effects (waterfall, rain, ocean, wind, thunder,
  birds, fire… synthesized), and My Sounds (his uploads).
- Interference upgrade: at high interference, lures are drawn preferentially from
  SIMILARITY GROUPS — letters that sound alike (B/D/E/G/P/T…), similar instrument
  timbres, similar effects (waterfall vs rain vs ocean) — so near-identical sounds
  run more often to throw him off. The existing typical N±1 repeat lures stay.

## I. The "overlooked" list — all approved by Patrick (2026-11-11 ~12:53 CST)
1. Built-in presets for Patrick's own protocol: Fast Visual 1.5s (image+position,
   87.5%), Audio Only, and Visualization Hold 5s (image+position, N=2, short flash,
   long hold — the image disappears and is held in the mind's eye).
2. Full backup/restore: one file exporting all of a user's data; import restores it.
3. Built-in delayed-recall transfer tests (photo recall after a delay; route recall
   next day), with dated results history — measuring transfer, not just game score.
4. Adaptive difficulty — ONLY if the user turns it on. Patrick's explicit condition:
   the game must never adjust difficulty on its own unless he enables it. Default off.
5. The 3D hovering-camera spatial mode (previously deferred D5): boxes in 3D space,
   camera moving, track which box lit up — allocentric position matching.

## J. Interference systems split (added 2026-11-11 ~12:54 CST)
- "Classic interference" (N±1 repeat lures) and "Group interference" (similarity-group
  lures) become two independent options, each with its own on/off and rate.
  (Patrick said "group interface" — read as group interference from context.)
- They can be run separately or combined in the same session.
- Extension (2026-11-11 ~13:01 CST): images and colors get interference grouping too,
  not just sounds. Users can assign their own uploaded sounds/images/colors to
  interference groups (named groups in the media library), and the Group Interference
  % controls how often lure items are pulled from those groups during play.
- Refinement (2026-11-11 ~13:03 CST): BOTH interference systems are settable PER
  MODALITY. Group interference for audio can run without image group interference,
  etc.; classic interference likewise has a per-modality rate. A global pair of
  controls sets the default for all modalities; per-modality overrides live in Setup
  as an interference matrix. Full customization per stream.

## F. Media library folders in Setup (added 2026-11-11 ~12:45 CST)
- In the settings/Setup area: upload/add his own images, sounds, and colors.
- Each media type has his own named folders (kept separate by type).
- Folders can be combined into one combined set ("folder") and he can play n-back
  using that set — the session's stimulus pools come from the combined folders.
- Existing custom uploads must migrate into a default folder, not be lost.

- Clicking an area shows, in addition to anatomy/history:
  - a written description of estimated everyday performance for that area at the
    user's current tier ("what this level looks like in daily life");
  - a comparison against the general population, including an explicit indication of
    whether the estimate falls in the gifted range.
