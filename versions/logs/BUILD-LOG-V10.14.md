# Steel Trap v10.14 — dramatic similarity/complexity ladder, 0.5–10 scale

Patrick (2026-12-30): "SOMETHING FEELS OFF ABOUT THE IMAGE COMPLEXITY AND
SIMILARITY. I DONT NOTICE MUCH OF A DIFFERENCE WHEN I PUT IT ON. I SHOULD
FEEL TREMENDOUS STRAIN ON COMPLEXITY 5 AND SIMILARITY 5" — then: "IS 1 TO 5
THE BEST WAY TO DO THIS OR SHOULD IT BE EVEN MORE INCREMENTAL?" — then the
scale clarification: "NO. I MEAN 0.5, 1 ALL THE WAY TO 9.5 10 INSTEAD OF
0.5, 1 TO 4.5, 5".

He was right about the old scaling: v10.13 similarity only faded colours
~18%/level and removed a pattern/accessory; complexity added a few corner
dots. v10.14 rebuilds both as real ladders.

## Scale: 0.5–10 in 0.5 steps (20 stops), migration ×2

- Similarity and complexity for images and sounds (incl. audio channels
  1–6 and Emotional Impact) now run **0.5 to 10 in half steps**.
- **Migration:** existing settings/setups/last-used values multiply by 2
  exactly once (old 1 → 2, old 2 → 4, old 5 → 10), guarded by a
  `levelScale: 10` marker in the settings object. Old game records display
  migrated values (e.g. an old similarity-2 game now reads similarity
  4/10). New records show the exact value, e.g. similarity 4.5/10.
- Defaults are unchanged in effect: complexity/similarity default 2
  (= old 1), Emotional default 6 (= old 3).
- Internal rendering level = external / 2 (quarter steps), so every 0.5
  stop interpolates trait size/count and detail density.

## Similarity = pool convergence (images: Regular crew + classics, Fresh)

- **0.5–1.5** — maximally distinct; colours push apart, own family/layout.
- **2** — clearly distinct identities/colours (the old baseline).
- **3** — colours converge partway.
- **4** — same family, clear trait differences.
- **5** — ears/pattern standardised, colours pulled close.
- **5.5** — hat standardised too.
- **6** — near family, 1–2 trait differences (crew: 4 body colours,
  eyes+mouth; classics: 4 base motifs × marks; fresh: inner count+shade).
- **6.5** — common body/base, eyes+mouth (or count) only.
- **7** — ONE medium trait differs (accessory type × colour / medium mark).
- **7.5** — one small trait, larger badge. **8** — one small badge.
- **8.5** — smaller mark, larger. **9** — one smaller mark.
- **9.5** — tiny dot, larger. **10** — NEAR-IDENTICAL: same
  character/shape/colour, difference is a single tiny dot's position.
- Identity traits are assigned by pool position, so every member stays
  distinct in principle at every stop — brutal, never impossible.
- **Lures:** at similarity ≥ 7.5 every built-in/generated pool item joins a
  near-twin group, so similarity-group lures draw near-twins (within the
  crew/classics cluster for Regular). Classic N±1 lures are near-twins by
  pool construction at high similarity.
- Classics converge by base motif: 5 = 8 bases, 6 = 4, 7 = 2, 7.5+ = one
  base motif (Gem) with the trait as identity. Regular classics are no
  longer silently swapped for a generated set at any level.

## Complexity = detail load

- **0.5–1** — cleanest (crew: no hat/accessory/pattern; shapes: bare).
- **2** — clean baseline. **3** — belt/buttons/wrist bands, ground flowers.
- **4** — patterned vest, belly dots, earring, satellites.
- **5** — hills/sun/clouds scene, necklace, pocket.
- **6** — trees, birds, checkered vest, stitching, texture lines.
- **7** — path/fence/speckles, patches. **8** — mountains, house, rainbow,
  gems, arm stripes, dense satellites.
- **9** — string lights, butterflies, hat flowers/feather, jewelry.
- **10** — MAXIMAL: sparkle field, distant tower, dense dots/patches —
  a rich scene around and on the image.
- At similarity ≥ 5 the complexity detail is **identical across the pool**
  (shared seed): pure encoding burden, never an identity cue. At 10/10:
  near-identical maximally detailed images differing in one tiny trait.

## Sounds (generated Fresh/Regular sets, all channels)

- Similarity: 2 = distinct family/pitch, 4 = same family clear pitch steps,
  6 = ~1-semitone steps, 7–8 = same pitch, brightness trait shrinking,
  9–10 = pitch steps shrinking to near-identical (~0.12 semitone at 10).
- Complexity: layered notes/texture/echo density interpolates every stop;
  10 = dense chord/arpeggio/texture stack (volume-capped per layer).

## Compatibility

- Fresh/Regular-generated descriptors are now `v:3` with a variant index;
  archived v≤2 descriptors replay with the old rendering exactly.
- Same `steeltrap_*` storage keys; resume/records/setups untouched apart
  from the one-time level migration. All other features retained.
- Sample sheets: `similarity-complexity-samples.html` (crew/classics/fresh
  grids at landmarks 0.5/2/4/6/8/10 + every similarity stop at complexity
  6) and `similarity-complexity-samples.svg` (crew grid).

## Validation

- `node --check` clean on all 5 script blocks; zero external references;
  plain jsdom load: zero page errors.
- jsdom suite 67/67: 20-stop selects + defaults; migration ×2 once-only;
  crew 12 distinct at **every** similarity stop 0.5–10 (complexity 10);
  crew detail grows 0.5<2<4<6<8<10; sim-10 crew identical except tiny dot;
  classics 16 distinct at landmarks; fresh 8 distinct at landmarks across
  3 templates + fresh-character family; sound pitch spread shrinks
  4 > 6 > 10 with 8 distinct pitches at 10; Regular crew 10/10 session
  pool + near-twin group + group lure is a near-twin; classics 4.5/4.5
  exact labels; Fresh 10/10 pool distinct; old setup applies migrated;
  old/new record descriptions exact (/10); full 10/10 session runs and
  saves a record showing similarity 10/10.
- Partials (honest): rendered look/feel is Patrick's play-test call (no
  screenshot renderer in the build environment); complexity 0.5–1 for
  classics/fresh shapes is "bare motif, larger" rather than a redrawn
  simpler motif; drum/nature sound families gain fewer complexity layers
  than tonal families; library/upload contents are not transformed by the
  levels (by design, as before).
