# Steel Trap — Iteration 7 Spec (v8: Emotional Impact mode + prominent own-file uploads)

Requested by Patrick, 2026-12-28. Base: build-v7 (Brain Workshop look, stimulus sources,
complexity/similarity, archive + libraries, moving-camera 3D blocks, rotating images).
Everything from v7 is retained; same `steeltrap_*` storage keys; plain Brain Workshop UI.
GitHub push only on Patrick's approval (not part of this build).

## 1. His own files, prominent and easy

Patrick: "the ability to put images, sounds, different files on there." Uploads existed in
v6/v7 but were buried. In v8:

- One obvious **"ADD YOUR OWN IMAGES / SOUNDS / VIDEOS"** path in three places: the Play
  screen card (renamed from "Custom Media"), the top of the Library tab, and inside the
  Emotional Impact card. Multi-file selection everywhere.
- Uploaded images/sounds are stored as data URLs in the stimulus pools (existing caps:
  ~1.5 MB images, ~3 MB sounds); videos go to IndexedDB as in v6 (not in JSON backup —
  stated plainly in UI and backup file).
- Uploads feed every source: Regular set (pools + media folders/sets, as before),
  a new **"My uploads"** Image/Audio source (only his uploaded items), personal libraries
  (uploaded items can be added to a library by reference — the file is stored once),
  3D block faces (existing spatial uploads + image stream), and Emotional Impact.
- Any uploaded image/sound/video can be flagged **Emotional** (checkbox in the Stimulus
  Library rows; uploads made from the Emotional card or with the Library-tab emotional
  checkbox are flagged automatically). Flagged items are the "My emotional uploads" source.

## 2. Emotional Impact mode (calm-under-pressure training)

Patrick: violent/intense images (not necessarily bloody), faces with emotions, and sounds,
flashing during play, "for training your emotional resilience" — staying calm under crisis.

- First-class setting combinable with any n-back configuration. Channels: **images only /
  sounds only / both**. Presentation: **brief full-screen flashes between/during trials**
  (unscored, distractor-style; flash rate % and flash duration adjustable), **as the
  stimulus itself** (emotional set becomes the Image and/or Audio stream; match judgments
  under emotional load), or **both**.
- Sources:
  a. **His own uploads (primary route for intense material).** The game ships no graphic
     or violent imagery of its own.
  b. **Built-in non-graphic sets:** procedurally drawn expressive faces (anger, fear,
     disgust, joy, sadness, surprise; expression extremity scales with intensity),
     symbolic tense scenes (storm, fire silhouette, looming shape, alarm rings/red flash,
     shattered-glass abstraction), synthesized alarming sounds (alarm, siren, shout-like
     formant burst, crash, heartbeat, dissonant cluster, rumble, shatter) via WebAudio.
     **Intensity 1–5** (1 = mild unease, 5 = strong alarm), plainly labeled.
  c. Source choice mirrors v7: Built-in regular set / Built-in fresh set (never repeats,
     own used-seed registry) / My emotional uploads / a personal library.
     Complexity 1–5 + Similarity 1–5 knobs apply to generated emotional sets.
- Honest framing: labeled emotional-resilience / calm-under-pressure training as Patrick
  intends; **no medical or therapeutic efficacy claims**. Brief plain safety note in the
  card: start low, stop anytime (exit-anytime saves), avoid intense sessions right before
  bed, lower intensity or stop if it leaves him agitated rather than calmer.
- Optional **calm self-rating** (1–10 before, 1–10 after, skippable) logged with the
  session record and shown in the Library tab so he can see the trend over time.
- Session archive records the emotional settings + exact emotional set (upload items by
  reference, not duplicated); emotional items can be added to libraries from the archive.
  Emotional settings are in presets and session snapshots. Built-in starter preset:
  "Emotional Impact: Calm Under Pressure (starter)" — low intensity, flashes, both channels.

## 3. Validation

node --check clean; forbidden-claim greps clean (no g-rating UI, no fluke odds, no
plaintext passwords, no therapeutic efficacy claims); jsdom suites zero page errors;
functional checks: upload flow (simulated files, emotional flag), emotional session in
each presentation style and channel combo, intensity changes generated sets, fresh
emotional sets don't repeat, archive records emotional settings, library add of emotional
+ uploaded items, "My uploads" source, calm rating logging, v7 data carry-over.
jsdom cannot verify actual audio/visual impact — named as a partial.

## 4. Addendum (same day): brainwave frequency layer (experimental)

Patrick: delta/theta/alpha/beta/gamma audio modes, frequency completely adjustable,
running during the game, volume adjustable while playing, on/off, and the game adapting
the frequency to what he's playing (e.g. visual play picks the frequency that would
supposedly help visual play). He also asked whether it is real — the UI reflects the
honest answer.

- Background layer independent of game audio: **binaural beat** (carrier left,
  carrier+Hz right; UI notes it needs headphones) or **isochronic/pulsed tone**
  (works on speakers). Player picks.
- Band presets Delta 0.5–4 / Theta 4–8 / Alpha 8–13 / Beta 13–30 / Gamma 30–100 Hz
  with defaults 2/6/10/18/40, plus exact-Hz slider + numeric (0.5–100, 0.1 steps)
  and adjustable carrier/base tone (60–400 Hz).
- Arena live bar during play: on/off toggle, current band/Hz label, volume slider.
  Settings persist; in presets, session snapshots, session record, and archive entry.
- **Adapt to mode** (opt-in): at session start picks the band conventionally claimed
  to suit the mode (visual/spatial → gamma 40; fast → beta 18; audio/memory → theta 6;
  Emotional Impact/calm → alpha 10). Labeled in UI as the conventional claim, not
  established fact. Never locks controls: manual Hz change overrides and turns Adapt off.
- Honest evidence note in the card: entrainment evidence is weak/mixed; the brain
  responds electrically at stimulation frequencies but reliable performance improvement
  is not established; benefit may be relaxation/placebo. Feature labeled Experimental.
  No efficacy claims anywhere.
