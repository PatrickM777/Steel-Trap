# Steel Trap — Build Log v8 (Iteration 7: Emotional Impact mode, prominent own-file uploads, brainwave frequency layer)

- **File:** `~/workspace/steel-trap/build-v8/steel-trap.html`
- **Size:** 599,614 bytes (v7 was 513,380 → +86,234)
- **Base:** `build-v7/steel-trap.html`, copied to a new `build-v8/` directory. build-v7 was not modified.
- **Spec:** `~/workspace/steel-trap/ITERATION-7-SPEC.md` including the same-day brainwave addendum.
- **Data carry-over:** all `steeltrap_*` keys unchanged; v7 records, libraries, fresh-used
  registry, keybinds and presets load as before (tested, including the v7 registry shape
  without the new emotional arrays). New settings default OFF, so old presets behave as before.
- **GitHub:** not pushed. Patrick approves pushes separately.

## 1. His own files, prominent and easy

Uploads existed in v6/v7 but were buried; now there is one obvious
**"ADD YOUR OWN IMAGES / SOUNDS / VIDEOS"** path in three places: the Play screen card
(renamed from "Custom Media & Background Music", now with a video input and a plain
explanation of where files go), the top of the Library tab, and inside the Emotional
Impact card. Multi-file selection everywhere (media-library folder uploads too).

- Images/sounds stored as data URLs in the stimulus pools (existing caps ~1.5 MB images,
  ~3 MB sounds, skipped files named in the alert); videos to IndexedDB as in v6.
- Uploads feed every source: Regular set (pools + media folders/sets), a new
  **"My uploads"** Image/Audio source (only his uploaded files; plain alert if fewer
  than 2), personal libraries (added by reference from the Library tab — the file is
  stored once, libraries/archive hold `{u:'poolKey:itemId'}` references), 3D block faces
  (existing spatial uploads + image stream), and Emotional Impact.
- Any uploaded image/sound/video can be flagged **Emotional** (checkbox on its Stimulus
  Library row; files added from the Emotional card, or with the Library-tab checkbox,
  are flagged automatically). Flagged files are the "My emotional uploads" source, with
  live counts in the source picker.
- Backup honesty: the JSON backup now carries an explicit note — uploaded images/sounds
  ARE included (inside the stimulus data, so the file can be large); uploaded videos are
  NOT (IndexedDB files, re-upload after a restore elsewhere), as before.

## 2. Emotional Impact mode — calm under pressure

First-class setting combinable with any n-back configuration, on Play and Setup (shared
config), labeled as emotional-resilience / calm-under-pressure training with **no medical
or therapeutic efficacy claims** and a brief plain safety note (start low, stop anytime —
exit-anytime saves — avoid intense sessions right before bed, lower/stop if it leaves him
agitated rather than calmer; "a training tool, not a medical treatment").

- **Channels:** images only / sounds only / both. **Presentation:** brief full-screen
  flashes during trials (unscored; flash rate % of trials + duration 150–1000 ms), as the
  stimulus itself (emotional set becomes the scored Image and/or Audio stream — plain
  alert if the needed stream is off), or both.
- **Sources:** My emotional uploads (the primary route for intense/violent material —
  **the game ships no graphic or violent imagery of its own**); built-in non-graphic sets;
  built-in fresh set (never repeats, own used-seed registry, 6,000 seeds per channel);
  or a personal library. Complexity 1–5 + Similarity 1–5 knobs apply to generated sets,
  as in v7. Emotional items carry their family as interference group, so classic/group
  lures, Reverse and Mirror work on the emotional stream unchanged.
- **Built-in images:** 12 families — drawn expressive faces (anger, fear, disgust, joy,
  sadness, surprise; brows/eyes/mouth extremity scales with intensity) and symbolic tense
  scenes (storm, fire silhouette, looming shape with eyes, alarm bell + rings, shattered
  glass, lightning). **Intensity 1–5** (1 = mild unease, 5 = strong alarm) scales
  expression, size, contrast and a red wash at 4–5.
- **Built-in sounds:** 8 synthesized families (two-tone alarm, siren sweep, shout-like
  formant burst — synthesized, no voice recording — crash, heartbeat whose rate rises
  with intensity, dissonant cluster, rumble, glass shatter). Intensity scales rate,
  pitch and volume (capped well below clipping).
- **Calm self-rating (optional, skippable):** 1–10 before (in the card) and 1–10 after
  (bar in the arena at session end), logged on the session record; trend list in the
  Library tab ("calmer +3" / "more wound up −2") so he can see the direction over time.
- Archive records the emotional settings + exact emotional set (uploads by reference);
  emotional items can be added to libraries from the archive. Settings are in presets
  and snapshots. New built-in preset: **"Emotional Impact: Calm Under Pressure
  (starter)"** — dual n-back, flashes both channels, built-in set, intensity 2.

## 3. Brainwave frequency layer (experimental)

Background layer independent of game audio, on Play and Setup, labeled **Experimental**
with a plain evidence note in the card: entrainment evidence is weak/mixed; the brain
responds electrically at stimulation frequencies but reliable performance improvement
is not established; any benefit may be relaxation/placebo. No efficacy claims anywhere.

- **Binaural beat** (carrier left ear, carrier+Hz right; UI notes headphones needed) or
  **isochronic/pulsed tone** (carrier amplitude-pulsed at the chosen Hz; works on speakers).
- **Bands:** Delta 0.5–4 (default 2), Theta 4–8 (6), Alpha 8–13 (10), Beta 13–30 (18),
  Gamma 30–100 (40) — plus exact-Hz slider + numeric input (0.5–100 Hz, 0.1 steps) and
  adjustable carrier/base tone (60–400 Hz). Manual Hz lands in its band automatically.
- **During play:** arena live bar with on/off toggle, band/Hz label, and volume slider;
  Hz/carrier/volume changes apply to the running layer without restarting. Toggling on
  in settings previews the layer; it starts with the session and stops at session end
  (unless previewing). Settings persist; in presets, snapshots, the session record,
  and the archive entry.
- **Adapt to mode (opt-in):** at session start picks the band conventionally *claimed*
  to suit the mode — visual/spatial → gamma 40, fast (interval ≤1.6s) → beta 18,
  audio/memory → theta 6, Emotional Impact/calm → alpha 10 — labeled in the UI as the
  conventional claim, not established fact. Adapt never locks controls: changing Hz by
  hand overrides it and turns Adapt off; the adapted choice is reflected in the controls
  and recorded as what actually played.

## Validation

- `node --check` on the extracted script: **clean**.
- Forbidden greps: "fluke" 0, "Table Rock" 0, plaintext-password storage 0; "gRating"
  hits are internal ids/field only (UI says Session Load Index, as in v7). No efficacy
  claims: the emotional card says "not a medical treatment"; the frequency card carries
  the weak/mixed-evidence note (present twice, Play + Setup).
- jsdom suite with a stubbed AudioContext, **54 checks, 54 passed, zero page errors**:
  - Boot/login; v7 records/library/fresh-registry carry-over; source pickers gain
    "My uploads"; emotional + frequency cards on Play and Setup; evidence/safety notes.
  - Upload flow with simulated files: emotional images/sounds/video flagged and counted,
    plain upload unflagged, per-file Emotional toggle works.
  - Emotional sessions run in flash (both channels), stimulus (image+audio streams
    replaced, archive source labeled Emotional Impact), uploads-flash (archive holds
    upload references, not copies), fresh (two sessions' emotional seeds disjoint,
    registry persisted, v7 seeds untouched), and library-source modes.
  - Intensity changes generated image rendering (red wash at 5); ≥10 emotional families
    reachable; "My uploads" image-stream session runs and archives references.
  - Library: uploaded files added by reference (target-library selection survives
    re-renders — a bug the first test run caught and this build fixes); calm trend
    renders with before→after delta.
  - Calm rating: before value from the card lands on the record, after-bar shows,
    rating 8 logged.
  - Brainwave: layer starts with session (binaural right oscillator = carrier+Hz),
    live volume applies to the running gain, exact-Hz override retunes live and lands
    in the right band, live toggle stops/restarts, layer stops at session end, record +
    archive carry the frequency summary; adapt mapping (visual→gamma, emotional→alpha,
    audio→theta, fast→beta) and adapted gamma/isochronic session recorded and reflected
    in controls; manual Hz turns Adapt off; settings round-trip; starter preset applies;
    Setup↔Play sync; all tabs render.
- jsdom has no real audio/canvas, so emotional sound playback, flash visuals and the
  frequency layer were verified by code path and node math with a stubbed AudioContext,
  not by ear/eye. Worth Patrick's first play: flash feel at 300 ms, built-in sound
  volume balance at intensity 4–5, and binaural audibility on his headphones.

## Partials (stated plainly — nothing silently dropped)

1. **Emotional stimulus stream needs the matching mode on** (Visual Image for images,
   Auditory for sounds); the game says so plainly instead of silently flashing. Videos
   can flash full-screen but cannot be the image stream (needs ≥2 still images).
2. **Built-in emotional sets are symbolic/drawn by design** — faces and tense scenes,
   not photographic or violent imagery. Intense material is his own uploads, as specified.
3. **Fresh emotional pools are finite** (6,000 seeds/channel ≈ 750 fresh sessions);
   exhaustion alerts plainly, reset shares the Library-tab fresh-pool reset.
4. **Frequency layer preview** starts only from a user gesture (toggle/checkbox/session
   start) — browsers block autoplay audio, so it never starts by itself on page load.
5. Carried from v7, unchanged: block-face image bounding-box clipped (no perspective
   warp); image rotation not applied to block-face image; archive uncapped but deletable;
   Shepard–Metzler no custom data; 3×3 position layouts; spatial neighbour-box lures;
   Audio 2 no folders/play sets.
