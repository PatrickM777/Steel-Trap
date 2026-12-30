# Steel Trap — Iteration 4 spec (Patrick, direct to Muse, started 2026-11-11 ~13:16 CST)

Base: v4 (`~/workspace/steel-trap/build-v4/steel-trap.html`, GitHub branch `iteration-3-v4`).

## A. Per-channel distractor rates (2026-11-11 ~13:16 CST)
- The distractor (interference) channels — distractor sounds, distractor images,
  distractor colors — currently share one rate control.
- Each channel gets its OWN separate rate: distractor audio %, distractor image %,
  distractor color %, independently adjustable (0–100), in Setup and mirrored in
  the arena summary. Session records store all three rates.
