# Steel Trap v8.1 — Build Log

Built 2026-12-28 from `build-v8/steel-trap.html` (599,614 B) → `build-v8.1/steel-trap.html` (**608,841 B**).
Single self-contained file, offline, no external dependencies. Same `steeltrap_*` keys.
Brain Workshop plain look unchanged. **Not pushed to GitHub.**

Patrick's ask (2026-12-28): "Does this have a way to save my setup so I don't need to
change inputs every time? If not, please add a setup save that lets me name setup
and put a description of it."

## Audit — what was already there vs missing

Already in v8:
- Named user presets: save current settings under a name, load from the dropdown,
  delete; built-in protocol presets undeletable. Stored per user in
  `steeltrap_presets_<user>` as bare settings objects.
- `getFormSettingsObject()` already captured the full configuration. Audited all 87
  `cfg-*` inputs against it: every setup input is captured (modes, N, speed, flash,
  lures, duration, distractor channels+rates, reverse/mirror + revMods, classic/group
  interference, audio set, image/audio source, complexity/similarity, adaptive, camera
  speed/mode, spatial faces, image rotation + animation, all emotional settings, all
  brainwave settings, per-modality interference overrides). The only uncaptured
  `cfg-*` ids are mirrors (`cfg-bw-hz-slider`, `cfg-bw-carrier-slider`,
  `cfg-duration-slider/text` — restored from their numeric partners), the per-session
  calm-before rating, and daily-log fields — none of which are setup.
- Backup export/import already covered every `steeltrap_*` key, presets included.

Missing (the actual gap behind Patrick's question):
- **No last-used setup persistence.** Login restored nothing; reopening the game
  reset every input to the HTML defaults. Added (below).
- No preset descriptions, no rename/edit/duplicate, no browsable list.

## What v8.1 adds

1. **Last-used setup auto-save/restore.** Any change to a `cfg-*`, `setup-*`, or
   `imx-*` control (Play, Setup, interference matrix) or the live frequency volume
   writes the full configuration to `steeltrap_lastsettings_<user>` (250 ms debounce).
   Applying a setup/preset/challenge and toggling the frequency layer also save;
   logout saves immediately. Login restores it, so reopening the game brings back
   exactly the inputs he last had. Per-user, like presets.
2. **Setup descriptions.** The save row in the Saved setups bar now has a name field
   AND a description field ("what it's for"). Storage per setup:
   `{ __setup: true, description, savedAt, settings }`. The selected setup's
   description shows next to the dropdown; built-in presets gained plain descriptions
   too. Overwriting an existing name asks first and keeps the old description if the
   description field is left blank. Built-in/default names are refused for user setups.
3. **Saved setups list + management.** A plain list under the Saved setups bar (and
   mirrored in the Setup tab's Stimuli card): name, description (or "No description"),
   and Load / Rename / Edit description / Duplicate / Delete buttons per setup.
   Names/descriptions are HTML-escaped; button handlers pass names URI-encoded, so
   quotes in names are safe.
4. **Backward compatibility.** Setups saved by v8 and earlier (bare settings objects)
   load unchanged with an empty description; editing a description or duplicating
   upgrades the entry to the new format. Challenge sending unwraps the new format so
   challenges still carry plain settings.
5. **Backup.** Descriptions and the last-used setup ride inside the existing JSON
   backup automatically (both are `steeltrap_*` keys); import now also re-applies the
   restored last-used setup immediately.

## Validation

- `node --check` on the extracted script: clean.
- Forbidden-claim greps: no fluke odds; "g-rating" appears only as pre-existing
  internal element ids (UI says Session Load Index, unchanged from v8); no plaintext
  password storage (the one grep hit is v8's cleanup code removing an old key).
- jsdom suite (stubbed AudioContext/alert/confirm/prompt): **38/38 passed, zero page
  errors** — last-used restore on login (N, interval, fresh source, complexity/
  similarity, camera, rotation, emotional, brainwave, reverse), autosave from Play
  and Setup inputs, save with name+description capturing the full settings object
  byte-for-byte, description line + list rendering on Play and Setup, scramble→load
  exact match, old-format preset load with empty description, built-in description
  display, rename/edit-description/duplicate/delete, backup export containing presets
  + lastsettings with descriptions, wipe→import restore, and a fresh-page reopen
  simulation restoring last-used inputs and listing saved setups with descriptions.

## Named partials

- Rename/edit-description use the browser's plain `prompt()` dialog — functional and
  obvious, not styled. Acceptable for the Brain Workshop plain look; can be replaced
  with inline editing if Patrick dislikes it.
- Last-used restore applies the saved configuration but does not re-select which
  named setup it came from in the dropdown (inputs match; the dropdown may show
  Default). Cosmetic only.
- jsdom cannot verify visual layout; the list is plain flex rows in the existing
  style. Worth Patrick's eyes on phone width.
- All v8 partials carried unchanged.
