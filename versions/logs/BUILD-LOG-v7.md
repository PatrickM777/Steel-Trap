# Steel Trap — Build Log v7 (Iteration 6: Brain Workshop look + stimulus sources, complexity levels, archive & libraries, moving-camera 3D blocks, rotating images)

- **File:** `~/workspace/steel-trap/build-v7/steel-trap.html`
- **Size:** 513,380 bytes (v6 was 460,607 → +52,773)
- **Base:** `build-v6/steel-trap.html`, copied to a new `build-v7/` directory. build-v6 was not modified.
- **Spec:** `~/workspace/steel-trap/ITERATION-6-SPEC.md` including both 2026-12-28 addenda
  (source-as-choice + complexity levels; moving-camera 3D blocks; rotating images).
- **Data carry-over:** all `steeltrap_*` keys unchanged; v6 records, pools, keybinds and
  presets load as before (verified in tests T9/T13b). New data uses new `steeltrap_` keys,
  so the existing full-backup export/import covers it automatically.
- **GitHub:** not pushed. Patrick approves pushes separately.

## Part 1 — Brain Workshop look, everything retained

- Plain sans-serif (Verdana) throughout; dark neutral background (#101010); light gray text;
  one muted steel-blue accent; neon colors, glow shadows, monospace type and the logo art
  removed everywhere (inline styles remapped file-wide; stimulus colors and the brain
  thermal scale are functional colors and were left alone).
- **Play screen is grid-first:** the 3×3 grid is now the dominant element (cells up to
  ~175px, viewport-scaled), centered, plain match buttons under it, Start under that.
  A lit position cell turns light gray like Brain Workshop's square. HUD, config summary,
  live-metrics and quick controls are quiet plain-text lines, still fully functional.
- Settings are plain option groups (no bordered neon cards) on both the Play screen and
  Setup; nav is plain text tabs (Play · Setup · Library · Brain Profile · Goals ·
  Challenges · Controls · Brain Anatomy · Scores · Nutrition · Transfer Tests).
- **Login lands on Play**, ready to start, instead of the Brain Profile.
- Nothing dropped: all eleven modalities, classic + group interference per modality,
  independent distractor rates, block-reversal Reverse, Mirror Match, opt-in Adaptive N
  (default OFF, unchanged), Patrick's three protocol presets, brain view + history,
  performance tiers labeled in-game estimates, honest labels (Session Load Index; no
  g-rating/fluke-odds claims in UI), salted-hash profiles, backup export/import, transfer
  tests, custom data + groups, media folders/play sets, any-key rebinding, exit-anytime
  saving with settings snapshot, nutrition guidance. All tabs render (test S10).

## Part 2 — Stimulus source choice, complexity, similarity

Per Patrick's clarification, fresh sets are a **choice, never forced**. Image source and
Audio source are chosen independently in Play and Setup (shared config):
**Regular set** (default; classic fixed stimuli, Brain Workshop-style play exactly as v6) /
**Fresh set (never repeats)** / **Library: <name>** for each personal library.

- **Fresh sets:** each session draws 8 generated images (and/or 8 sounds) whose seeds have
  never been used in any past session; they repeat within the session as n-back requires,
  and the next fresh session's set is completely different. Pools are seed-addressed
  procedural generators: 12 image families × seeds = **12,000** distinct images (inline SVG
  rendered deterministically from the seed), 10 sound families = **10,000** distinct
  synthesized sounds (WebAudio). Used seeds persist in `steeltrap_freshused_<user>`; the UI
  shows how many remain, and if the pool runs out the game says so plainly and refuses to
  start a "fresh" session rather than silently repeating (test T11). A reset button exists
  in the Library tab with a plain warning that past stimuli can then reappear.
- **Complexity 1–5** (images and sounds separately): how complex the stimuli themselves are
  — image 1 = simple shape → 5 = detailed multi-element scene; sound 1 = simple tone →
  5 = rich layered sound (harmonics, second notes, noise texture).
- **Similarity 1–5**: how alike the set's stimuli are. Sets are generated around a shared
  template (family/palette/layout for images; timbre/pitch family for sounds) with variation
  scaled by the level — 1 = very distinct, 5 = very alike, hard to tell apart. At high
  similarity the whole set shares one family, so similarity-group lures draw near-identical
  foils (test S3).
- **Complexity applies in both modes:** Fresh rounds use the chosen levels; Regular at
  1/1 is exactly the v6 classic pools, and Regular with either knob above 1 uses a **fixed
  generated set** at those levels — the same set every session at the same settings, like
  Brain Workshop's fixed letters — without consuming the fresh pool (tests T4/T5).
  Library items keep the complexity they were created with; the knobs do not alter library
  contents (stated in the UI).
- Generated items carry their family as interference group, so classic + group lures,
  Reverse blocks and Mirror Match (generated images are asymmetric by construction) all
  work unchanged. Settings (source/complexity/similarity) are in presets and session
  snapshots; old v6 presets/settings load as Regular classic (test T13b). The Audio Only
  preset therefore still plays letters; no preset forces a fresh set.

## Part 3 — Session archive + personal libraries (new Library tab)

- **Archive:** every session with Image and/or Audio on is archived at start
  (`steeltrap_archive_<user>`) with date, mode summary, source labels, and the exact image
  set + sound set as seed descriptors (classic sessions archive their classic item ids).
  Open any past session to see every image and play every sound; entries deletable.
- **Libraries** (`steeltrap_libraries_<user>`): named libraries holding image seeds and/or
  sound seeds — images-only, sounds-only, or mixed. Create/rename/delete; add single items
  or a whole session set from the archive; remove items; merge two libraries into a new
  one. Image and Audio source pickers are independent, so library A images + library B
  sounds combine (test T6b); "Use in next session" sets both pickers from one library.
  A library with fewer than 2 items of the chosen kind refuses to start with a plain
  message instead of a broken session.
- Everything persists as small seed descriptors (no bitmaps/audio data) and is inside the
  existing JSON backup (test T10).

## Addendum A — Moving-camera 3D blocks

The 3D spatial mode is rebuilt as the mode Patrick described: 18 blocks (3×3×2) on a
larger canvas (560×400), one block lights up per trial, and the camera **continuously
orbits and moves around, above, under and over** the arrangement (yaw orbit + pitch swing
through under/over + dolly breathing + slight roll at high intensity), with per-face depth
sorting and shading and a small orientation post at one corner. Track which block lit up —
identity in space, not screen position.
- **Camera movement 0–10** (0 = still, 10 = fast/aggressive) and **camera path**:
  Hover above / Orbit around+above / **Full dive (under+over, default)**.
- **Images on the lit block:** Auto (image-stream image when Image is on) / Image stream /
  My uploaded face images (v6 behavior) / None. With Image on, the trial's image (classic,
  fresh, or library — source/complexity/similarity all apply) is drawn on the lit block's
  faces. Add Audio for a dual task as before.
- Interference (neighbour-box lures), Reverse blocks, and now **Mirror Match** (mirrored
  block position) all apply to the spatial stream.

## Addendum B — Transforming/rotating images

Image-stream option: **Image rotation** Off / 45° / 90° / 135° / 180° / Random angle
(direction varies per trial), and **Rotation display**: Appears rotated / Rotates away and
back / Rotates and stays (animated across the flash). A match is the same image N back
after mentally rotating it back — identity + rotation both held. Works with Regular, Fresh
and Library sources and the complexity/similarity levels; rotation settings are in presets
and session snapshots.

## Validation

- `node --check` on the extracted script: **clean**.
- Forbidden greps: "Table Rock" 0, "fluke" 0, UI "encrypt" claims 0, plaintext-password
  storage 0 (one hit is the v6 safety comment removing legacy plaintext). "g-rating" hits
  are internal element ids/field name only; the UI label is Session Load Index. Remaining
  `#ff00ff`/`#00ffff` are distractor-color stimuli, not chrome.
- jsdom suites, **48 checks, 48 passed, 0 failed, zero page errors** (jsdom's
  "HTMLMediaElement pause not implemented" notices are a jsdom limitation on the v6 video
  path, not page errors):
  - Boot/login lands on Play; defaults Regular/1/1 with Adaptive N OFF; v6 custom image +
    records carry over.
  - **Fresh image session + second fresh image session share zero image seeds**; same for
    sounds; used registry persists; archive holds both exact sets.
  - Regular classic pools unchanged; Regular generated set identical across sessions and
    consumes no fresh seeds; Similarity 5 = one shared family with group lures appearing;
    Complexity changes rendering; Similarity 1 families vary.
  - Mirror + fresh images place targets; Reverse + fresh image/audio finishes and saves
    exactly one record with source settings in the snapshot.
  - Library created, filled from archive, selected as source; library A images + library B
    sounds combine in one session; archived session reopens with images rendered.
  - Exhausted fresh pool alerts plainly and does not start; settings round-trip including
    source/complexity/camera/rotation; v6 settings load as Regular classic; presets apply
    (Audio Only = regular letters, Fast Visual 1.5s); Setup↔Play sync both directions;
    all tabs render.
  - 3D blocks: spatial+audio+fresh-image session runs, lit block carries the image-stream
    item, dive camera pitch goes under (<−0.4) and over (>0.4) while yaw keeps orbiting,
    hover stays above, movement 0 is still, mirror-spatial targets place and mirror math
    is correct.
  - Rotating images: every trial at ±90° in fixed mode, targets remain same-identity,
    rendered transform carries the rotation, random angles come from the step set, Off =
    upright.
- jsdom has no canvas 2D or WebAudio, so block rendering and generated-sound playback were
  verified by code path and camera math (null-guarded, same idioms as v6), not by pixel or
  audio output. Worth Patrick's eyes/ears on first play: camera feel at movement 3 vs 6+,
  and generated-sound volume balance across families.

## Partials (stated plainly — nothing silently dropped)

1. **Block-face image is bounding-box clipped per face**, not a true perspective warp of
   the image onto the face quad. It reads clearly as "image on the block"; exact projective
   mapping was not faked.
2. **Image rotation applies to the image stream in the grid.** It does not rotate the
   block-face image in 3D mode, and the separate Rotation-shape modality keeps its own
   existing rotation behavior.
3. **Fresh pools are finite by design** (12,000 images / 10,000 sounds ≈ 1,500 / 1,250
   fresh sessions at 8 per session). Exhaustion is announced, never silently repeated;
   reset is available with a warning.
4. **Archive grows without a cap** (each entry is small seed data; entries are deletable
   individually). No auto-pruning was added silently.
5. Carried from v6, unchanged: Shepard–Metzler 3D rotation has no custom data; position
   grid stays 3×3 with named layouts; 3D spatial group lures use neighbouring boxes by
   design; Audio 2 has no folders/play sets.
