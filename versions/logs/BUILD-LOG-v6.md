# Steel Trap — Build Log v6 (Iteration 5: Video Clip N-Back + custom data for all modes)

- **File:** `~/workspace/steel-trap/build-v6/steel-trap.html`
- **Size:** 460,607 bytes (v5 was 410,891 → +49,716)
- **Base:** `build-v5/steel-trap.html`, copied to a new `build-v6/` directory. build-v5 was not modified.
- **Spec:** `~/workspace/steel-trap/ITERATION-5-SPEC.md` including Addendum A.
- **Data carry-over:** all `steeltrap_*` keys unchanged; v2–v5 data loads (verified by the legacy suite below).

## What was built

### Video Clip modality (new first-class `video` mode)
- Combinable with every other mode; appears in the arena config card, the Setup screen (shared single config, both directions), the reverse-mode modality list, the profile mode filters, the anatomy tab, the interference matrix, the HUD live scores, session records (`modStats.video`), the scoresheet (new Video column), CSV export (new "Video Acc" column), challenges (`videoAcc`), and the config summary line.
- Own bindable match action — **22nd rebindable action**, default key **B** (KeyB), shown on the new VIDEO CLIP MATCH button and in the rebind table.
- **Stimulus sources:** 6 built-in procedurally animated canvas scenes (Drifting Blobs, Rolling Waves, Bouncing Ball, Orbiting Moons, Rising Bubbles, Sliding Bars — no embedded video files), or **My Videos** (user uploads). Source is a per-configuration choice; choosing My Videos with no uploads gives the standard "pool has no active stimuli" alert instead of a broken session.
- **Uploads in IndexedDB:** blobs stored in database `steeltrap-media`, store `videos` (id, user, name, folderId, group, duration, addedAt, blob); object URLs rebuilt at login. All IndexedDB code is guarded — if IDB is unavailable the upload still plays for the session and the UI says so plainly. Pool items never carry blobs/URLs, so session snapshots stay clean.
- **Snippet controls** (the core of the request), in both Setup and the arena: snippet length 0.5–10s in 0.5s steps or **Full clip** (default 2s); start **Beginning / Random point / Resume where it stopped**; **Video sound Off by default / On**. Playback starts at trial onset and is cut at the next trial; clips shorter than the snippet loop. A match is the same *clip* as N back, regardless of which part played — stated in the UI. Sound-on plus an audio mode is the player's choice; a note in Setup says exactly that.
- **Interference:** classic + group, independent on/off + % for video, global defaults plus a per-modality matrix row. Built-in scene groups: Flowing motion / Orbiting & bouncing / Sweeping patterns. Uploaded videos are assignable to named, user-editable groups in both the Media Library and the Stimulus Library, and group/folder changes sync back into the IndexedDB record.
- **Reverse blocks:** supported — sequence identity is the clip sequence (token plumbing added).
- **Mirror Match:** supported for scenes *and* uploads via a horizontal flip (CSS transform on the canvas/video element); the unflipped identical clip is the lure, and the on-screen label flags "MIRRORED". Mirror and Reverse remain mutually exclusive.
- **Brain model:** video region weights added (occipital .9, MT/MST .85, fusiform .8, parahippocampal .5, hippocampus .5, SPL .5, precuneus .4, dlPFC .5 — estimates like all weights), including a **new MT/MST Motion Areas region** with description, history (Allman & Kaas; patient L.M.), everyday-performance text, and "what helps" entries. Occipital and fusiform training texts now name Video, Mirror Match for video, and Reverse over video sequences, per spec §8. The region has no SVG path, like the other hidden regions — it appears in the "also training below the surface" readout, which is the existing pattern for path-less regions.
- **Backup honesty:** the backup panel states that video files live in IndexedDB and are not in the JSON backup; export adds a `videosNotIncluded` name list when uploads exist, and import shows the same note when restoring such a backup. Nothing claims videos were restored.

### Addendum A — custom data + interference groups for all modes
- **Relational:** the 8 built-in categories are now pool items; users can create their own categories with their own analogy pairs (Media Library form: name + one "A : B" pair per line, ≥2 pairs). Custom categories get folders, play sets, weights, toggles and interference groups; a group lure pulls a *different category from the same group*. Play sets now include relational folders.
- **Arithmetic:** users can add their own problems (expression + result) as custom problem sets with folders/groups. When any custom problems are active, the arithmetic stream draws from them instead of the generator (same pattern as audio "My Sounds"); same-result/different-expression targets prefer another custom problem first.
- **2D Rotation:** uploaded images join the rotation pool as rotatable stimuli (they render through the existing image path inside the rotated display), with groups (built-ins start in a "Step shapes" group).
- **Position:** custom **layouts** — named active-cell subsets (≥2 cells) selectable in Setup/arena; position stimuli then only land on those cells. Position **similarity groups** default to neighbouring cells (rows, columns, corners, edge centers) and are user-editable in the Stimulus Library panel; group lures pull another cell from the target cell's groups. Layouts/groups persist per user (`steeltrap_poslayouts_<user>`, `steeltrap_posgroups_<user>`, both inside the JSON backup).
- **3D Spatial:** user images can be uploaded as box/panel faces (Media Library section); during a session the lit box's top face shows the face image, affine-clipped to the face polygon. Face items are group-assignable in the library.
- **Audio 2:** tones gained similarity groups (Low <300 Hz / Mid 300–700 / High >700, plus user-assigned groups) and group lures — this also closes the v4 logged partial "audio2 tones have no similarity groups" for this build line.
- **Uniformity verified** for audio / image / color / video: folders, combined play sets, weights, toggles and groups all operate through the same generalized media-library code (the library now covers 8 media types).

### Bug fix carried in this build
- The v5 code referenced an undefined `RELATIONAL_LIBRARY` in the reverse-block foil path for the relational mode (would have thrown if that exact path was hit). Reverse foils for relational now resolve through the relational pool; covered by a regression test (reverse + relational session saves cleanly).

## Validation

Standard checks:
- `node --check` on the extracted script: **clean**.
- Forbidden greps, all **0**: "Table Rock Lake", "fluke", "metabolic activation", "steeltrap_saved_password", UI "encrypt" claims.

jsdom smoke suite (26 checks total, **26 passed, 0 failed, zero page errors**):

Main suite (19):
- T0/T0b boot + login, no page errors.
- T1 video present in the config object with defaults (source=builtin, snippet=2, start=begin, sound=off).
- T2 Video+Position session: early exit saves **exactly 1** record; record has `modStats.video`; settings snapshot has `modVideo`.
- T3 snippet settings (3.5s / random start) persisted in the saved record's settings snapshot.
- T4 Media Library renders VIDEOS section + upload input; T4b RELATIONAL / ARITHMETIC / ROTATION / 3D SPATIAL sections render.
- T5 IndexedDB-absent path: `loadVideoUploads()` resolves, `videoIDBAvailable === false`, no throw.
- T6 custom relational category created via the real form handler, saved to localStorage, and a combined play set created with a relational folder map.
- T7 custom arithmetic problem created via the real form handler and drawn from in a generated sequence (share of custom-text trials ≥40%; target trials correctly use a same-result/different-expression problem).
- T8 a video's group assignment **persists after a full pool reload** (pool item, saved localStorage, and the media-library group registry all carry it).
- T9 regressions: built-in preset applies; interference-matrix override for video reaches `effectiveIntFor('video')` in-session (group rate 77); transfer tests render; backup export runs (jsdom lacks `URL.createObjectURL`, so the game's own guarded fallback message fires — expected); anatomy brain + living profile refresh without errors.
- T10 reverse-block sessions with video, and with relational, both save exactly one record each.
- T11 Mirror Match + video sequence contains video targets (mirror flips generate scored mirror trials).
- T12 a saved position layout [0,4,8] restricts every sequence position to those cells.
- T13 position group lures actually appear at group 100% / classic off with a diagonal-only group.

Legacy suite (7):
- L1 a v5-style stimuli store (no new pools) keeps the user's custom image; L2 new pools default in (6 video scenes, 8 relational categories); L3 keybinds saved before v6 gain the video bind (KeyB) on load; L4 the video key hint renders; L5 a v5 media library migrates to all 8 types; L6 "My Videos" with zero uploads alerts and does not start; L7 zero page errors.

Note: jsdom has no canvas 2D context or media playback, so built-in scene *rendering* and actual video *playback* were verified by code path (null-guarded, same idioms as the existing spatial canvas) rather than by pixel output.

## Partials (stated plainly — nothing silently dropped)

1. **Shepard–Metzler 3D rotation: no custom data.** Per Addendum A §4, flat images were not faked into the true-3D rotation mode; it ships without custom stimuli, as the addendum prescribes.
2. **Position: arbitrary grid sizes not shipped.** The engine, displays and mirror math are built on the 3×3 grid throughout; the addendum's "grid size **and/or** active-cell subsets" is satisfied by named active-cell subsets (layouts). The in-game panel states this limitation openly.
3. **3D Spatial: group *lures* not shipped.** User face images and group *assignment* shipped; spatial lure generation still uses neighbouring boxes by design (the interference matrix now says so in the row instead of "no groups").
4. **Audio 2: no folders/play sets.** Groups, weights and toggles shipped; the tone pool is synthesized frequencies, so folder organization does not apply.

Mirror Match on uploaded videos shipped in full (same CSS-flip mechanism as scenes) — no partial needed there.

## Observed pre-existing behavior (not a v6 change, flagged for honesty)

`endSessionEarlyAndSave` requires at least one scored log entry; in a pure Reverse session, logs are written at block boundaries, so exiting before the first block pair completes aborts without saving. This is unchanged v5 logic, noticed while testing reverse + video.
