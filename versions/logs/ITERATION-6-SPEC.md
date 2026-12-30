# Steel Trap — Iteration 6 Spec (v7): Brain Workshop look + fresh stimulus sets, session archive, personal libraries

Requested by Patrick, 2026-12-28. His words in substance: "Make Steel Trap more like Brain
Workshop in look and layout. I want it to feel like Brain Workshop but retain everything you
added. I'm not playing it because I don't like the look of it." Plus a new stimulus system:
images (and sounds) that never repeat from one session to the next, every session's set saved
so he can go back, see/hear everything, pick favorites into his own separate little libraries
(images in one, sounds in another, or both together), combine libraries in any variation, and
use a library or combination as a session's stimulus source.

Base: `build-v6/steel-trap.html` (460,607 B). Output: `build-v7/steel-trap.html`, single
self-contained file, offline, no external dependencies. **No GitHub push** — Patrick approves
pushes separately. All `steeltrap_*` localStorage keys unchanged so v6 data carries over.

## Part 1 — Brain Workshop look and feel, everything retained

Brain Workshop (the classic dual n-back program) is: near-black background, one large 3×3 grid
dominating the screen, plain light squares that light up, simple sans-serif text, restrained
colors, straightforward options, minimal chrome. v6's neon-terminal look (monospace, glowing
greens/yellows, dense HUD panels, logo art) is what Patrick is rejecting.

Changes:
- **Type & color:** plain sans-serif throughout; dark neutral background (#101010-ish);
  light gray text; one restrained accent (muted blue) for active/selected states; no neon,
  no glow shadows, no monospace except where numbers/tables genuinely read better.
- **Arena dominated by the grid:** the 3×3 grid becomes the largest element on the Play
  screen (cells ~150px, scaling with viewport), centered, with the match buttons in a plain
  row under it and Start under that — Brain Workshop's arrangement. The quick-control bar,
  config summary, live-metrics ticker and challenge banner become quiet single lines of plain
  text (still present, still functional, no longer panel-styled). Session settings stay on
  the arena below the grid (as in v6) but restyled as plain option groups, and on the Setup
  screen as before — choose settings → play on the grid → simple results (the existing
  finish alert + scoresheet).
- **Plain chrome everywhere:** top bar becomes a simple title + user + logout line (logo art
  removed); nav becomes plain text tabs; preset bar, config cards, tables, buttons, inputs
  all restyled flat and neutral. Secondary screens (Profile, Goals, Challenges, Controls,
  Anatomy, Scores, Nutrition, Transfer, Setup) keep every feature, plainly styled.
- **Landing:** after login, land on the Play Arena (Brain Workshop opens ready to play),
  not the Living Brain Profile. Profile remains one tab away.
- **Nothing dropped:** all eleven modalities, classic + group interference per modality,
  independent distractor rates, block-reversal Reverse, Mirror Match, opt-in Adaptive N
  (default OFF), Patrick's three protocol presets, brain view + history, performance tiers
  labeled in-game estimates, honest labels (Session Load Index; no g-rating/fluke odds),
  salted-hash profiles, backup export/import, transfer tests, custom data + groups, media
  folders/play sets, any-key rebinding, exit-anytime saving with settings snapshot,
  nutrition guidance. Anything that genuinely cannot be retained gets named as a partial
  in the build log — not faked.

## Part 2 — Fresh sets, session archive, personal libraries

### Fresh stimulus sets (default ON for Image and Audio)
- Each session draws a set of images never used in any previous session; images repeat
  *within* the session as n-back requires, the next session's set is completely different.
  Same for sounds.
- **Procedural pools, seed-addressed:** a generated image is fully described by a seed
  (integer); a generated sound by a seed. The pool is the seed space, partitioned into
  families so similarity-group lures keep working:
  - Images: 12 families (e.g. polygons, rings, grids of dots, bars, blobs, stars, spirals,
    checker patterns, arcs, triangles, waves, crosses) × 1,000 seeds each = **12,000**
    distinct images, rendered as inline SVG from the seed (deterministic PRNG). At 8 images
    per session that is ~1,500 sessions before exhaustion.
  - Sounds: 10 families (bell tones, plucks, soft synth notes, filtered-noise nature-like
    effects, chirps, low pulses, marimba-like, flute-like, drum-like, chimes) × 1,000 seeds
    = **10,000** distinct synthesized sounds via WebAudio (pitch/timbre/envelope from seed).
- **Used-tracking:** `steeltrap_freshused_<user>` = `{img:[seeds…], snd:[seeds…]}` persisted.
  A fresh draw picks unused seeds only (spread across families so group lures have mates),
  marks them used at session start, and never draws them again. The UI shows how many fresh
  images/sounds remain; if a pool runs low (< 2 sessions' worth) or out, the game says so
  plainly (alert + note in the source picker) instead of silently repeating — falling back
  to the classic set only with that notice shown.
- **Set size:** 8 images / 8 sounds per session (Brain Workshop uses 8 letters; enough
  distinct stimuli for targets + lures at any N).
- **Controls:** per-modality source picker (arena + Setup, shared config):
  Image source: `Fresh set every session (default)` / `Classic built-in set` /
  `My library…`; Audio source: `Fresh set every session (default)` / `Classic sound set
  (letters/instruments/nature/uploads)` / `My library…`. Turning fresh off restores exactly
  the v6 behavior. The Audio Only protocol preset sets Audio source to Classic (letters are
  the point of that protocol); Fast Visual and Visualization Hold use fresh images.
- Fresh items carry their family as their interference group, so classic + group lures,
  Reverse blocks and Mirror Match (generated images are asymmetric by construction) all
  work unchanged.

### Session archive
- Every session that uses generated stimuli (fresh or library) is archived at session start
  to `steeltrap_archive_<user>`: date/time, mode summary, N, and the exact image seeds +
  sound seeds in the set. (Classic-set sessions have nothing new to archive; the archive
  notes the source used.)
- New **Library** tab: archive list (newest first). Open any past session → see every image
  in its set (rendered from seed), play every sound, and add any item (or the whole set)
  to a personal library. Archive entries can be deleted individually.

### Personal libraries
- `steeltrap_libraries_<user>`: named libraries, each holding image seeds and/or sound
  seeds — images-only, sounds-only, or mixed, as Patrick described. Create, rename, delete;
  add items from any archived session; remove items; view/hear contents.
- **Combining:** the Image source and Audio source pickers each accept any library that
  contains that kind, and the two pickers are independent — so library A images + library B
  sounds is a normal combination. A "merge into new library" action combines two libraries'
  contents into a new one. Library sessions reuse their stimuli across sessions (that is
  the point of a library) and do not consume fresh-pool seeds; they are still archived.
- A library needs ≥ 2 items of the chosen kind to run a session; the picker says so plainly
  if a chosen library is too small, instead of starting a broken session.

### Persistence & backup
- Images/sounds persist as seeds (small integers), never bitmaps/audio data.
- New keys all start `steeltrap_`, so the existing full-backup export/import includes the
  archive, libraries and used-seed registry automatically.

## Validation (same standard as prior builds)
- `node --check` on extracted script; forbidden greps (g-rating as a claim, fluke odds,
  plaintext password storage, invented personal detail) = 0 in UI text.
- jsdom smoke suite, zero page errors: boot/login; arena is the landing screen; a fresh
  image session and a second fresh image session share **zero** image seeds; same for
  sounds; used registry persists; an archived session reopens with its exact set; a library
  is created, filled from a session, and selected as a session source (session pool =
  library items); library A images + library B sounds combine; classic source still works;
  v6 data (records/pools/keybinds) loads unchanged; Adaptive N still default OFF.
- Report size + results in `build-v7/BUILD-LOG-V7.md`, partials named plainly.

## Addendum (Patrick, 2026-12-28, later same day) — source is a choice; complexity levels

This overrides "fresh-set as default" above:

1. **Stimulus source is a per-session choice**, independently for images and for sounds:
   **Regular set** (classic fixed stimuli, Brain Workshop-style play exactly as before) /
   **Fresh set** (never-before-used generated set) / **My library** (a chosen personal
   library; image library and sound library chosen independently, so combinations work).
   Regular is the default selection; fresh is never forced.
2. **Complexity levels, two independent dimensions, for images and likewise for sounds:**
   - **Complexity 1–5** — how complex the stimuli themselves are (images: simple shape →
     detailed multi-element scene; sounds: simple tone → rich layered sound).
   - **Similarity 1–5** — how alike the stimuli in the set are to each other (very distinct
     → very similar, hard to tell apart). Sets are generated around shared templates
     (family/palette/layout for images; timbre/pitch family for sounds) with controlled
     variation scaled by the similarity level.
3. **Complexity applies in both modes:** a fresh-set round can be played at a chosen
   Complexity + Similarity, and a regular-set round can also have complexity turned up.
   Implementation: Regular at Complexity 1 / Similarity 1 is exactly the v6 classic pools.
   Regular with either knob above 1 uses a **fixed generated set** at those levels — the
   same set every session at the same settings (like Brain Workshop's fixed letters), not
   consuming the fresh pool. Library items keep the complexity they were created with
   (the knobs do not alter library contents) — stated plainly in the UI.
4. Plain labels, honest framing: "Complexity" and "Similarity" with a one-line description
   each; difficulty knobs only, no claims about what they train.

## Addendum A (Patrick, 2026-12-28) — moving-camera 3D blocks
Enhance the 3D spatial mode into the mode Patrick originally described: blocks in a 3D
arrangement, one lights up each trial, camera continuously moves around/above/under/over —
genuinely disorienting — track WHICH block lit up (identity in space, not screen position).
Sound stream can be added (dual), images can appear on the lit block's faces, and everything
earlier applies (source choice, complexity, similarity, interference, reverse/mirror).
Camera movement adjustable 0–10 (still → aggressive) plus camera path: Hover above /
Orbit around+above / Full dive (under+over, default).

## Addendum B (Patrick, 2026-12-28) — transforming/rotating images
Image stream option: image appears rotated (45/90/135/180 or random angle, direction
varies); match = same image N back after mentally rotating it back — hold identity AND
rotation. Display choice: appears rotated / rotates away and back / rotates and stays.
Combinable with sources and complexity/similarity.
