# Steel Trap v10.5 — images in all boxes, not just the middle

Patrick (2026-12-30): "i think you misunderstood. i dont want images to just
go to the middle. i want them to go to the middle but also other boxes. fix
that"

## Root cause (reproduced in jsdom on v10.4)

`renderTrialStimuli` chose the stimulus cell as:

```js
const cellIdx = usePos ? item.pos : 4;
```

With Position ON, the image already appeared in the position cell — all nine
boxes, center included (verified scripted, cells 0–8). But with Position
OFF (image-only), the fallback pinned every image to the center cell (4):
scripted trials for cells 0–8 all rendered the image in cell 4. That
fallback predates v10.3; the v10.3 center-cell work made it the visible
behavior Patrick reported.

## Fix

```js
const cellIdx = (usePos || useImg || useRot || useCol) ? item.pos : 4;
```

The image — and the other grid visuals, rotation shape and color — now
always appears in the trial's cell: all nine boxes, middle included,
whether or not Position itself is being judged. `item.pos` is generated
every trial regardless of active modalities, and custom position layouts
still constrain which cells are picked. Scoring is unchanged (image match
judges image identity; position match still only scored when Position is
on). No plus/crosshair returns (v10.3 behavior kept).

## Validation

- `node --check` clean on all 5 script blocks; zero external references.
- jsdom scripted trials, cells 0–8 each: image-only → image in wanted
  cell 9/9; image+position → image cell == position cell 9/9;
  rotation-only 9/9; color-only 9/9.
- Live session (image-only, Space start, 0.3s trials): images visited
  8 distinct boxes in ~5s — not pinned center.
- Regression: Space starts session; Esc saves a record
  (`steeltrap_records_<user>` gained 1 record); word-feedback entry point
  present; zero page errors. 9/9 checks passed.
- Diff vs v10.4 is only the cell-choice line, its comment, and one
  comment update.

File: `steel-trap.html`, 850,702 bytes (v10.4: 850,050), single file,
offline, same `steeltrap_*` keys, all features retained. Not pushed to
GitHub.
