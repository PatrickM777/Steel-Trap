# Steel Trap — Iteration 5 Spec (Video Clip N-Back Mode)

Requested by Patrick, 2026-11-11 ~21:01 CST, in his words: "I want you to include a video clip nback mode. You can also add in your own video and you can determine how much of that clip is played during n."

Base: `~/workspace/steel-trap/build-v5/steel-trap.html` → new build dir `~/workspace/steel-trap/build-v6/`.
All existing `steeltrap_*` storage keys and data carry over unchanged. No regressions to v2–v5 features.

## The mode

1. **New modality: Video** (id `video`), a first-class stream alongside position/image/color/audio/audio2/relational/arithmetic/rotation/3D modes:
   - Appears in the Setup screen matrix and the arena config, freely combinable with other modalities, mode-isolation rules apply as for others.
   - Own match key (new bindable action — rebinding list grows to 22 actions), own HUD row (correct/wrong/%), own session-record stats, own performance tracking, own brain-preview weights (ventral visual stream + motion areas MT/MST, labeled estimates like all other weights).
   - Match = the current stimulus is the **same clip** as the one N trials back. Identity is the clip itself, not the playback window.

2. **Stimulus sources** (mirroring the audio sound-set design):
   - **Built-in animated scenes** (default set): ~6 visually distinct procedurally animated scenes rendered live on a canvas in the arena cell (e.g., drifting shapes, flowing gradient waves, bouncing trail, orbiting dots, rising bubbles, sweeping bars). Each scene is a distinct identity. These are the "synthesized" video set — no embedded video files, keep the single-file size sane.
   - **My Videos**: user uploads. Media Library gains a **Videos** tab with the same folder system, combined play sets, and similarity-group assignment as images/sounds/colors.

3. **Upload storage — IndexedDB, not localStorage.** Video files are far too big for localStorage. Store uploaded video Blobs in IndexedDB (db `steeltrap-media`, store `videos`: id, name, folderId, group, duration, addedAt, blob). Create object URLs at load. Guard all IDB code so the game still runs where IndexedDB is unavailable (uploads then last for the session only, and say so in the UI note). Metadata (name/folder/group) also mirrored into the existing media-library state so folders/sets/groups behave identically to other types.
   - Backup export/import: video blobs cannot ride in the JSON backup. Export lists uploaded video names in a `videosNotIncluded` note; import must not break or claim the videos came back. Keep this honest and quiet — one line in the backup section.

4. **"How much of the clip is played" — snippet controls** (the core of Patrick's request), per video modality in Setup + arena:
   - **Snippet length**: seconds, 0.5–10 in 0.5 steps, plus **Full clip**. Default 2s. This is how much of the clip plays each time that clip appears as a stimulus.
   - **Snippet start**: **Beginning** (always from 0:00) / **Random point** (a different window each appearance — same clip, new view; harder) / **Resume** (continue from where that clip last stopped). Default Beginning.
   - If the clip is shorter than the snippet, loop it. Playback starts at trial onset; if the snippet would run past the next trial onset, it is cut there.
   - **Video sound**: Off (default, muted) / On. When On and an audio modality is also active, that's the player's choice — no special handling beyond a small note in Setup.

5. **Interference, same system as every visual modality:**
   - Classic (N±1) and Group interference, each independent on/off + % for the video modality, global defaults apply as usual.
   - Group lures pull a *different clip from the target clip's similarity group*.
   - Distractor channels are unchanged (video is a scored modality, not a distractor).

6. **Rules:**
   - **Reverse blocks**: supported (sequence identity = clip sequence), same as other modalities.
   - **Mirror-match**: supported — the hit rendering is the clip/scene flipped horizontally (CSS transform on the video/canvas element); the unflipped identical rendering is the lure. If this proves fragile for uploaded videos in validation, ship it for built-in scenes at minimum and log the partial honestly.

7. **Brain descriptions:** mirror-match and reverse name the video mode where applicable in region descriptions, consistent with Patrick's standing requests for those two rules. Video mode's "what helps this area" / everyday descriptions follow the existing honest labeling.

## Validation (same standard as prior builds)
- `node --check` clean on the extracted script.
- Forbidden greps = 0: "Table Rock Lake", "fluke", "metabolic activation", "steeltrap_saved_password", UI "encrypt" claims.
- jsdom smoke suite, zero page errors: config includes video; a session with Video (built-in scenes) + Position runs and saves on early exit with exactly one record; snippet settings persist in the settings snapshot; media-library Videos tab renders; IDB-absent guard path doesn't throw.
- Regression: prior feature spot-checks (presets, interference matrix, transfer tests, backup export) still pass.
- Report file size, check counts, and any partials plainly in `BUILD-LOG-V6.md`. No silent partials.

## Addendum A — Custom data + interference groups for ALL modes (Patrick, 2026-11-11 ~21:08 CST)

Patrick's words: "make it so all modes let you add your own data and not just for interference group but let me also add interference group for video clips."

1. **Video interference groups — explicit confirmation.** Uploaded videos are assignable to named similarity groups, exactly like images/sounds/colors; the video modality's group % controls group-lure pulls. (Already in §2/§5 above; this addendum makes it a headline requirement, not an implication.)

2. **Every mode gets "add your own data"**, integrated into the existing media-library / stimulus-picker patterns (folders, play sets, weights where those already exist):
   - **Relational**: users create their own categories and analogy pairs (stored like the built-in 8×10 library), usable in play sets, assignable to groups.
   - **Arithmetic**: users add their own problems (expression + result) as custom problem sets; assignable to groups (e.g., problems with close results grouped together).
   - **Rotation (2D)**: users add their own shapes — uploaded images usable as rotation stimuli (rotated in-plane), alongside the built-in shape set; assignable to similarity groups.
   - **Position**: custom layouts — user-defined grid size and/or active-cell subsets saved as named layouts; position similarity groups = editable cell groups (default: neighboring cells).
   - **3D spatial (hovering camera)**: user images applicable as the box/panel faces in that mode; assignable to groups.
   - **Audio / audio2 / image / color / video**: already covered by the media library — verify uniformity (folders, play sets, groups, weights) rather than rebuilding.
   - **3D rotation (Shepard–Metzler)**: custom user data is genuinely hard here (it needs true 3D objects). Do NOT fake it with flat images. If no clean option fits this pass, ship without it and log it as an explicit partial with the reason in BUILD-LOG-V6.md.

3. **Interference groups generalize**: every modality's custom data (and built-ins where the pattern already exists, e.g., letter similarity groups) can be assigned to named groups, and the existing per-modality classic/group % controls govern pulls. Group membership is user-editable in the library, not hard-coded.

Validation additions: smoke checks that a user-added relational pair and a user-added arithmetic problem can be created, saved, and appear in a play set; a video assigned to a group persists its group after reload (localStorage metadata path); no new page errors. Log any addendum item not completed as a named partial.
