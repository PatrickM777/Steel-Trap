# Steel Trap — Iteration 4 (v5) Build Log

Base: `~/workspace/steel-trap/build-v4/steel-trap.html` (407,585 bytes) copied to
`~/workspace/steel-trap/build-v5/steel-trap.html` and modified in place.
Final size: **410,891 bytes** (diff vs v4: 66 changed lines, all distractor plumbing).
Spec: `~/workspace/steel-trap/ITERATION-4-SPEC.md` section A. Work confined to build-v5/.

## The change: one shared distractor rate → three per-channel rates

The unscored distractor channels (audio / image / color) previously shared a single
rate input. They now have independent rates everywhere they are configured, stored,
and fired:

- **New settings fields:** `distRates: { audio, image, color }`, each 0–100 (step 1
  inputs). The legacy `distRate` field is still written on every settings object as
  **the max of the three**, so older readers (old challenge payloads, the CSV
  fallback path, any v4-era tooling) keep seeing a sensible single number.
- **`resolveDistRates(s)`** (new helper) is the single resolution path: new
  `distRates` win per channel; any channel missing from `distRates` falls back to the
  legacy single `distRate`; nothing at all falls back to the historical default 25.
  Values are clamped to 0–100. **`readDistRateInput(id, dflt)`** is the single DOM
  reader (config paths default an empty field to 25, as the old `|| 25` did; the
  engine passes default 0, as the old `|| 0` did — legacy empty-field semantics kept).
- **Setup screen:** the single "Distractor Rate" row became three rows
  (`setup-dist-rate-audio/img/col`, step 1, `onchange="syncConfigFromSetup()"`),
  beside the existing per-channel distractor pool pickers. `syncConfigFromSetup` and
  `syncSetupFromConfig` move all three values — same single shared config object as
  the rest of Setup ↔ Arena sync; nothing forked.
- **Arena:** the quick controls `cfg-dist-rate-audio/img/col` replace `cfg-dist-rate`.
  These are the same inputs `getFormSettingsObject()` reads, so arena, Setup, presets,
  challenges, and the session snapshot can never diverge.
- **Config summary line** (arena + Setup): now appends a Distractors segment listing
  each *enabled* channel with its own rate, e.g. `Distractors: audio 70% / image 10%`
  (channels at 0% or switched off are omitted).
- **Engine (`runDistractors`):** each channel rolls independently against its own
  rate per trial; the early-out only triggers when all three rates are ≤ 0. A channel
  at 0 never fires. Distractor stimulus selection (user-picked pools via
  `sessionActiveItems`) is unchanged.
- **Records / snapshots:** `sessionSettingsSnapshot` comes from
  `getFormSettingsObject()`, so every saved record now carries
  `settings.distRates {audio, image, color}` (plus the legacy max `distRate`).
  Challenges send the same object, so they carry the three rates too.
- **CSV export:** the "Distractor Rate" column became "Distractor Rates A/I/C" with
  values like `100/0/0`, resolved through `resolveDistRates` so v4-era records with
  only the legacy rate export as e.g. `40/40/40`.
- **Backup/restore:** `exportBackup()` dumps all `steeltrap_*` localStorage keys
  wholesale; presets and records (which contain the snapshots) ride along with the
  new fields automatically — verified by design and by the snapshot test below.

## Backward compatibility

- A v4-era saved preset, challenge, or record with only `distRate: 40` loads as
  audio/image/color = **40/40/40** (via `resolveDistRates` in `applySettingsObject`).
- Mixed objects (partial `distRates` + legacy `distRate`) resolve per channel:
  specified channels win, the rest inherit the legacy rate.
- Built-in protocol presets contain no distractor fields → all channels resolve to
  the default 25, exactly as a v4 fresh config behaved.

## Validation

- `node --check` on the extracted single `<script>`: **clean**.
- Forbidden greps on the final file, all **zero**: "Table Rock Lake", "fluke",
  "metabolic activation", "steeltrap_saved_password", "encrypt". Honest labels
  intact (Session Load Index; "training emphasis (estimate)"; SPECT caption).
- **New v5 jsdom suite (`/tmp/sttest/smoke_v5.js`): 25/25 passed, zero page errors.**
  Covers: salted register/login; three rate inputs present in Arena + Setup and the
  old single inputs gone; `resolveDistRates` unit behavior (legacy → all-equal,
  per-channel override, default 25, clamping 0–100 incl. fractional rates); legacy
  config loads as 40/40/40 in the arena; Setup → arena sync of 70/10/0 and the
  settings-object snapshot; summary line shows per-channel rates; **engine:**
  audio 100 / image 0 / color 0 → 13 distractor utterances across 12 driven trials
  (start trial + 12), image display never shown, grid border/glow never set;
  image 100 only → distractor symbol shown (🦋), audio silent (0 utterances), color
  still never fires; color 100 only → grid border/glow set; a completed session's
  record snapshot contains `distRates {100, 0, 0}` and legacy `distRate: 100`;
  regression spot checks — a standard Position+Audio dual session and a Mirror-Match
  session both run to completion and save.
- **Regression suites against the v5 file:** v4 suite **65/65**; v3 suites
  **32/33 + 32/33** — byte-for-byte the same results as against the pristine v4
  file. The two non-passes are pre-existing v3-era assertions invalidated by v4's
  intentional design (SPECT palette tops out at white-hot `rgb(255,255,255)` instead
  of pure red; v4 grew the binding list from 21 to 23 rows). Verified by re-running
  both v3 suites against the untouched v4 file: identical failures, identical values.
  Nothing in this iteration touches bindings, brain coloring, or those code paths
  (66-line diff, all distractor plumbing).

## Partials / deferred

**None.** The spec's single item shipped in full: independent per-channel rates in
Setup + arena, per-trial independent engine rolls, three rates in every settings
snapshot/record, legacy single-rate configs loading as all-three-equal, and backup
inclusion via the whole-store export.
