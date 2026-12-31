# Steel Trap v10.18 — build log

Built 2026-12-30 from v10.17 (996,449 B) → v10.18 (1,000,004 B), single file, offline, same `steeltrap_*` keys, all features retained. Not pushed to GitHub.

Patrick: "I WANT YOU NOW TO MAKE THE IMAGE DIFFERENCES BE SOMETHING OTHER THAN A DOT. THAT SEEMS LAME"

Standing rules honoured: NO UGLY BARS, NO CROWDING OF WORDS EVER (no UI layout changes this build; help wording kept short).

## What was wrong

At similarity 9.5–10 the single identity trait degenerated into a bare dot whose position around a ring was the identity. Lame, and it trained position-of-a-dot rather than encoding a real feature.

## What changed

- The identity trait is now always an **emblem**: star, heart, bolt, moon, flower, leaf, diamond or crown, in one of four colours (red, blue, green, purple). Shape × colour = 32 values, so pools of 8 (Fresh), 12 (Trap Crew) and 16 (classics) are all distinct in principle — hard, never impossible.
- Trait count shrinks first (many traits → eyes/mouth → accessory → one emblem), then emblem **size** shrinks every half-stop, monotonically: radius 6.0 → 5.0 → 4.2 → 3.6 → 3.45 → 3.0 across similarity 7.5 → 10.
- How it is worn, by similarity:
  - **7.5–8:** chest-badge emblem (gold-rimmed badge on the belly / bottom of motif)
  - **8.5–9:** hat-pin emblem (on the cap / top of motif)
  - **9.5–10:** tiny chest-pin emblem (emblem only, white halo, centre of belly/motif) — near-identical images differing in one small but interesting trait.
- Applies everywhere the dot did: Trap Crew, classics, Fresh character family, Fresh shape families. Medium trait at similarity 7 (and the 5–6.5 classic/fresh marks) now use the same emblem set, larger.
- Lures unchanged: at similarity ≥7.5 pool members are near-twins, so group lures draw near-twins differing only in the emblem.
- Help text updated: "10 = near-identical, one tiny emblem (star/heart/bolt/moon)".
- Legacy kind names (`tiny`/`smaller`/`small`) map onto `charm`/`pin`/`badge` in the renderer, so any archived params still render — with an emblem, never a dot.

## Sample sheets

- `emblem-trait-samples.html` — emblem set, Trap Crew at similarity 6/7/8/9/10, classics at 10.
- `emblem-trait-samples.svg` — Trap Crew ladder at similarity 8/9/10.

## Validation

- `node --check` equivalent (vm.Script) clean on all 6 script blocks; zero external references.
- Extracted rendering functions, 280/280 checks: 32 emblem values distinct; emblem radius strictly shrinks each stop; kind ladder badge → pin → charm; Trap Crew 12 distinct and classics 16 distinct at **every** similarity stop 0.5–10, at complexity 2 and 10; all 13 Fresh families 8 distinct at similarity 6.75–10, complexity 2 and 10.
- jsdom full-page session: create profile, Characters only, similarity 10 + complexity 10, start, run, stop — zero page errors (only jsdom "not implemented" notices for media pause/alert).

## Partials (honest)

- Rendered look/feel of the emblems at play size is Patrick's play-test call.
- Archived Fresh descriptors at high similarity now replay with the emblem trait instead of the old dot (intended — the dot is gone).
- Sound similarity ladder unchanged (pitch/brightness trait); Patrick's complaint was about image differences.
