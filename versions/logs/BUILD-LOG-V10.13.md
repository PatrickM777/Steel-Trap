# Steel Trap v10.13 — Trap Crew findable (Patrick: "I DONT SEE TRAP CREW IN THERE")

Base: v10.12 (928,984 B) → v10.13 (940,160 B). Single file, offline, same
`steeltrap_*` keys, all features retained. Not pushed to GitHub.

## What was actually wrong (verified in v10.12 code)

1. The Images settings page (I) never mentioned Trap Crew at all — no
   section, no names, no choice.
2. Pool toggles do not live in Setup; they live in the Stimulus Library
   (Other Screens › Stimulus Library, or the button in Setup's
   "Stimuli & Music" card). There the 12 characters were appended after
   the 16 classics inside a plain "Images" box with **no group heading** —
   only labels like "Bramble (character)" at the end of a long list that
   starts with two audio boxes.
3. Worse: Regular source at complexity/similarity above 1 silently
   swapped the pool for a fixed generated set, so "characters only at
   similarity 2" would never have shown the named crew.
4. Migration itself was sound: saved pools merge defaults by id, so a
   pre-v10.11 profile gets the 12 characters appended **enabled**. It
   just wasn't persisted until some later save, and nothing in the UI
   told Patrick they were there.

## Fixes

- **Images page (I)** now has a clear **"Trap Crew characters"** section:
  all 12 names (Bramble, Pip, Mabel, Rusty, Noodle, Queenie, Biscuit,
  Violet, Tank, Pepper, Sunny, Moss), current selection status, and
  one-tap rows **Characters only (Trap Crew) / Classics only / Both
  (classics + Trap Crew)** with a ● selected marker. Works by click,
  Space, or Enter (Enter activates these rows instead of leaving
  settings).
- Choosing a set forces Image source = Regular (the crew lives there),
  turns the Image modality on, saves the pool, and refreshes status
  everywhere. Characters only / Classics only deactivate everything
  else in the image pool (including uploads); Both re-enables all 28
  built-ins and leaves uploads as they were.
- **Stimulus Library** Images box: one-tap choice buttons + status at
  top, then clear headings **Classics (16)**, **Trap Crew characters
  (12) — Characters**, and **Your uploads / custom images** when present.
- **Play config card and Full Setup** both gained a "Trap Crew
  characters:" button row (Characters only / Classics only / Both) with
  a live "Now using: …" status line naming the crew.
- **Regular + crew active uses the real pool at any similarity/
  complexity** (no generated-set bypass). Crew variants converge as
  similarity rises (colours move toward the family average; pattern
  removed at 4, accessory at 5) and gain deco detail as complexity
  rises. Archive label records e.g. "Regular set (Trap Crew characters
  only) · Complexity 1 · Similarity 2".
- **Migration persisted immediately**: loading a pre-crew saved pool
  appends the 12 characters enabled and writes the merged pool back to
  storage at once.

## Exact click path for Patrick

Press **I** on the Play screen → under **Trap Crew characters**, click
**Characters only (Trap Crew)** (or arrow to it and press Enter/Space).
Set Image similarity to 2 on the same page. Esc back to Play, Space to
start — every image is a Trap Crew member.

## Validation

- `node --check` clean on all 5 script blocks.
- jsdom **25/25, zero page errors**: old-profile migration (12 crew
  appended enabled + persisted, classics kept), I opens Images page
  with section/names/choices, click Characters only (crew only active,
  source Regular, image modality on, ● selected shown), session pool
  at similarity 2 is exactly the 12 crew with correct archive label,
  sim5/cx5 variant convergence + deco, Classics only, Both, keyboard
  Enter path, Stimulus Library headings/buttons/names, Play + Setup
  status lines.

Partial: rendered look on Patrick's screen is his play-test call.
