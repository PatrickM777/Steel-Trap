# Steel Trap v9.8 — Build Log

Built from `build-v9.7/steel-trap.html` (759,997 B) → `build-v9.8/steel-trap.html`
(793,805 B), single self-contained offline file, same `steeltrap_*` keys plus
new settings fields. Not pushed to GitHub.

Patrick (2026-12-30): key settings next to each modality, multiple buttons per
mode; up to 6 audio channels, at least 2 sounds at once. Addition same day:
image rotation 0–360° in fine (1°) steps with his increment system.

## Part 1 — Key bindings next to each modality

- Game Type settings (C): every modality row shows its key(s) right next to
  it — `Use position: Yes    Key: A`, `Use audio 3: Yes    Keys: ;, M`.
  Directly under each is its key row: **Space or click = change** (then
  "press a key…", Esc cancels), **Right arrow = add another key** for the
  same mode, **Left arrow = remove the last key**. "Reset all keys to
  defaults" row at the end; Controls screen also has Change / + Add key /
  Remove key / Reset per action.
- Multiple keys per modality all trigger the match. In-session match labels
  and button hints show the first key plus `+N` when more are bound.
- Conflicts never silently steal: binding a used key asks
  **Replace** (remove from the other mode) / **Keep both** (pressing triggers
  both) / **Cancel**. Reserved keys Space / P / F8 warn before binding.
- Bindings persist per profile (`steeltrap_binds_<user>`), ride in saved
  setups + last-used (`keyBinds` in the settings object), and in backups
  (all `steeltrap_*` keys). Defaults unchanged (A position, S image, L audio
  1, K audio 2, …); new defaults: Audio 3 `;`, Audio 4 `'`, Audio 5 `,`,
  Audio 6 `.`.
- v9.7 keyboard navigation retained; capture works from paged settings and
  Controls, mouse or keyboard.

## Part 2 — Six audio channels

- Audio 1 = legacy audio (letters default), Audio 2 = legacy audio2 (tones),
  Audio 3–6 new (`aud3`–`aud6`). Defaults: only Audio 1 on; channel set
  defaults letters / tones / instruments / nature / tones / letters, ears
  both / both / left / right / left / right.
- Sounds settings (S): per channel — on/off with key shown, key row, sound
  set (letters / instruments / nature / tones / my sounds), ear
  (left/both/right), source (regular / fresh never-repeating / my uploads /
  library), complexity 1–5, similarity 1–5, volume %, classic interference
  % and group interference % overrides (-1 = follow global).
- All enabled channels sound simultaneously, each an independent n-back
  stream with own match judgment, scoring, and per-mode record breakdown
  (Audio 1…6 right/wrong/% with interference % next to the channel when it
  had interference, v9.7 record format). Gain staging scales simultaneous
  sounds by 1/√(active channels) × per-channel volume so six at once do not
  clip badly; ear assignment separates them. Spoken letters overlap in both
  ears — noted in UI as the player's choice.
- Honest UI note on the Sounds page: auditory working-memory capacity is
  around 3–4 items for most people; 6 channels is a training ceiling, not a
  recommendation. Start with 2.
- Mode naming lists Audio 1…6 (canonical Dual/Triple/Quad/Pentuple kept);
  objective line names each audio channel. Fresh/archive/library sources
  work per channel (fresh seeds drawn per channel and marked used; archive
  keeps the channel-1 set as before). Emotional/frequency layers untouched.
- Migration: v9.7 setups/last-used load with audio → channel 1,
  audio2 → channel 2 (set/ear/source/complexity/similarity carried), 3–6 off.

## Addition — Image rotation 0–360°

No reason to limit rotation to coarse presets. Rotation mode select keeps
Off / 45° / 90° / 135° / 180° quick presets and Random (now any degree
0–359 each trial), plus **Custom angle**: a degree setting 0–360 in 1°
steps (type it, Left/Right arrows in paged Images settings, number input in
Full Setup). Its increment checkbox follows Patrick's system generalized to
360: checked = equal divisions of 360 (1/8 = 45°, 1/12 = 30°, snap to
multiples), unchecked = 1° steps. Applies to appears-rotated / rotates away
and back / rotates and stays, grid images, and 3D block-face images.
Recorded in settings description/records (`image rotation 37°`), saved in
setups/last-used (`imgRotDeg` + increment state), objective line reflects
the angle.

## Validation

- `node --check` equivalent: all 3 script blocks parse clean; no external refs.
- jsdom suite 1: **34/34** — add second key, primary `+1` label, conflict
  replace, remove guard, reset, settings collect/apply (channels + binds +
  interference override), v9.7 migration, Game/Sounds paged rows, scripted
  2-channel simultaneous session scoring per channel, second bound key
  triggers, record per-mod + interference label, 6-channel session + record
  breakdown, persistence across reload. Zero page errors.
- jsdom suite 2 (rotation): **18/18** — 1/8 of 360 = 45 exact, snapping,
  1/12 = 30, unchecked 1°, percent increments unchanged (1/8 = 12.5),
  37° session stimuli + `rotate(37deg)` transform, objective, record
  description, persistence, random 0–359, Images page rows.

## Partials

- Rendered look/feel and real simultaneous-audio intelligibility are
  Patrick's play-test call (jsdom stubs WebAudio/speech).
- Archive stores the channel-1 sound set (as before); channels 3–6 fresh
  seeds are marked used but their exact sets are not separately archived.
- Channel 2 non-tone sets play through the channel engine; similarity-group
  lures use item-kind groups (letters/instruments/nature/tone bands).
- Setup (legacy) screen exposes rotation degrees; per-channel audio config
  lives in paged Sounds settings (values preserved through Setup sync).
