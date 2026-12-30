# Steel Trap v10.11 — Build Log

Date: 2026-12-30. Base: v10.10 (867,921 B). Output: `steel-trap.html`
(884,100 B), single file, offline, zero external references, same
`steeltrap_*` storage keys, all features retained. Not pushed to GitHub.

Patrick: "make images not ugly. i dont want a square border on them. get
that out. just have image and make them look better and also have
character images that look similar to each other. make them interesting
and unique" + "you can keep old ones too but no square borders or
borders".

## No borders anywhere on images

- **The square**: the gray position square (85% cell) sat behind every
  image. It now shows only when no image/rotation picture occupies the
  cell — it is the position stimulus itself, and the picture's own cell
  carries position. Image + position = just the image, no box.
- Classic set: stroke outlines removed from all 16.
- Fresh generated: shape outlines removed, checker frame rect removed,
  complexity ground-bar removed.
- Emotional: square backdrop → soft round glow; complexity-5 frame
  rect removed.
- CSS: `img,svg{border:none;outline:none}` globally; grid cell media,
  uploaded images, library/archive previews, distractor panel, and the
  spatial/rotation/video canvases all borderless.

## Old sets kept

- Classic 16 kept with same ids/motifs, redrawn richer and borderless
  with names: Mountain, Berry, Gem, Star, Leaf, Pinwheel, Planet,
  Honeycomb, Sunrise, Kite, Wave, Acorn, Rocket, Castle, Flag, Flame.
- Saved pools refresh built-in art in place on load (toggles, weights,
  groups, folders preserved) so nobody keeps the old bordered art.
- Fresh families unchanged; pre-v10.11 archived descriptors carry no
  version flag and keep drawing from the original 12 families, so old
  sessions replay with the exact images they had. New descriptors
  carry `v:2`.

## Character cast — the Trap Crew

12 characters added to the Regular image pool (now 28: 16 classic + 12
characters), group "Characters" for similarity-group interference.
One family, same round body plan, each an individual: Bramble (pointy
ears, leaf, scarf), Pip (cap, happy eyes), Mabel (floppy ears, bow,
glasses), Rusty (wink, eyepatch, stripes), Noodle (antennae, star
eyes/hat), Queenie (crown, bowtie, heart), Biscuit (sleepy, cap,
scarf), Violet (horns, headband, stripes), Tank (headband, flat
mouth), Pepper (bowtie, grin), Sunny (antennae, leaf, heart), Moss
(horns, leaf, glasses, sleepy). Flat borderless SVG, works on grid,
block faces, library/archive previews, rotation wrap.

## Fresh characters

New 13th fresh family "Characters". Template seed = family look, item
seed = individual; similarity scales straying (sim 5 near-twin, sim 1
clearly different crew member), complexity adds hat (2), pattern +
accessory (3), prop balloon/flower (4), sparkles (5). Measured trait
differences vs a reference individual over 60 draws: sim 1 = 267,
sim 5 = 36.

## Samples

`image-samples.svg` / `image-samples.html` in this folder: full cast +
classic set on white for visual check.

## Validation

- `node --check` clean on all 5 script blocks; zero external refs.
- jsdom 20/20, zero page errors: pool 16+12, saved-pool art refresh
  with toggle/weight/group preserved, no classic outlines/frames, 12
  distinct character SVGs, character image in all 9 cells, **no square
  behind image in image+position**, position-only square intact,
  Characters family drawn by fresh v2 (21/400 templates), old
  descriptors never remap, similarity ordering, fresh character
  render, checker/emotional borderless, live session + record saved.

Partial: rendered look/feel is Patrick's play-test call.
