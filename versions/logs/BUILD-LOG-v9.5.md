# Steel Trap v9.5 — Build Log

**File:** `steel-trap.html` — 691,640 bytes (v9.4: 691,512), single file, offline, same `steeltrap_*` keys, all v9.4 features retained. Not pushed to GitHub.

## Bug report (Patrick, 2026-12-29)

> "steel trap is messed up. when i select image and position only and try to play. i get audio and position"

## Root cause (reproduced in jsdom before fixing)

The modality row bindings were never wrong. The trap was the **exit path**:

- In the paged settings (Choose Game Type), clicking "Use image" → Yes and "Use audio" → No correctly set position+image.
- Exiting with **Enter** or the **← Back (Esc) button** kept the selection → session ran image+position. ✔
- Exiting with the **Esc key** silently **discarded every change** made since the settings screen opened (v9.2 Brain-Workshop-style "Esc: cancel", snapshot taken on open, restored on Esc) → selection reverted to the previous position+audio, and the session ran audio+position with no visible sign anything had been thrown away. ✘

v9.4 made this worse by labeling the on-screen button "← Back (Esc)" — teaching that Esc means "back" — while the Esc key itself meant "cancel everything." Same key, opposite results depending on whether he clicked the button or pressed the key.

Reproduction (v9.4, jsdom): paged settings → image on, audio off → Esc → mods back to `pos+audio`, title "Dual 2-Back", session snapshot `modAudio=true, modImg=false`, match labels position+audio. Enter/Back-button exits and legacy cfg inputs all behaved correctly.

## Fix

- **Every exit from paged settings now keeps the changes exactly as shown**: Esc key, Enter, ← Back button, paging between settings screens, shortcut clicks. The snapshot/discard mechanism is deleted entirely; there is no cancel path.
- On exit, settings persist as the last-used setup (`steeltrap_lastsettings_<user>`), so the selection also survives reopening the game.
- Footer now reads "Esc: back (changes kept) · Space: modify option · Enter: back (changes kept)"; Help text updated to match. No "discard" wording remains.
- Secondary fix found during the audit: Full Setup screen sync looked for checkbox `setup-mod-aud2`, but the element id is `setup-mod-audio2`, so audio2 state never synced into the Setup screen (stale checkbox could then overwrite cfg when any other Setup field changed). Fixed the id mapping.
- Secondary fix: `syncConfigFromSetup()` omitted ear assignment (`audEar`/`aud2Ear`), resetting it to "both" whenever a Setup-screen field changed. Now preserved from cfg.

## Validation

- `node --check` on extracted JS: clean. Grep: no `bw9DiscardSettings`/`listSnapshot` remains; no "fluke" text.
- jsdom suite **119/119 passed, zero page errors**, including:
  - Image+position via paged settings exiting by Esc / Enter / Back button — selection kept, title "Position, Image", session streams and match labels exactly image+position, no audio.
  - Combos via paged settings + Esc exit: audio+position, image only, pentuple (pos+color+image+audio+audio2), arithmetic+position, color+position, audio only — session snapshot streams and match labels exact for each.
  - Every paged modality row (position, color, image, audio, audio2, arithmetic, relational, rotation, spatial 3D rotation, 3D spatial, video) toggles only its own checkbox, on and off.
  - Legacy cfg-input path: image+position, audio+position, image only.
  - Last-used persistence after Esc exit, saved-setup object round-trip, and fresh-login restore all preserve image+position with audio off.
  - Full Setup sync: audio2/image/audio states correct both directions; unrelated Setup edit does not resurrect audio or drop image.
  - Regression: SPACE start / ESC cancel, interference increment step 87.5 → 100 (1/8) kept after Esc, back navigation Other → Nutrition → Esc → Other → Back → Play, V theme toggle.

## Partials

- Rendered look/feel remains Patrick's call (jsdom verifies state, streams, and labels, not pixels/audio).
- Behavior change to note: Brain Workshop's Esc-cancel is gone by design — settings changes are always kept, matching the Back button Patrick asked for in v9.4. If he ever wants a true "cancel my changes" option, it should be an explicit labeled button, not the Esc key.
- v9.4 partials carried unchanged.
