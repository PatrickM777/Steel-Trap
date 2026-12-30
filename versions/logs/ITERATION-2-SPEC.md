# Steel Trap — Iteration 2 spec (Patrick, direct to Muse, 2026-11-11 ~12:05 CST)

Patrick chose to direct changes to Muse directly rather than via Gemini.
Base: the merged v2 build (`~/workspace/steel-trap/build/steel-trap.html`, on GitHub branch `merged-build-v2`).
Nothing here replaces v2 until Patrick approves; build in a separate dir, deliver as a new download + branch.

## A. Brain anatomy & history (new/restored, shared component)
1. An Interactive Anatomy & History section with real history content per brain area
   (e.g., Phineas Gage for frontal/PFC; H.M. for hippocampus; Broca's "Tan"; Wernicke; etc.).
   Patrick notes he never actually got the history in any Gemini version.
2. The brain graphic — here AND in the user brain profile — must look like an actual brain
   (anatomically drawn), not an abstract diagram.
3. Drag with the mouse to rotate it and view individual areas; zoom in/out.
   (Single-file offline constraint: anatomical SVG with multiple views — left lateral,
   right lateral, medial, top — drag rotates between views; hippocampus/parahippocampal/
   cingulate/precuneus/retrosplenial live on the medial view, where they anatomically are.)
4. Granularity: middle level — "not super broad." Split into named areas: hippocampus,
   parahippocampal cortex, parietal lobe regions, etc. Functional groupings also available
   (visual, spatial, working memory/control, auditory, language, memory).
5. Clicking a broad or specific area shows its description + history + training relevance —
   in the anatomy section and in the profile.
6. ADDENDUM (2026-11-11 ~12:12 CST): the brain must be anatomically correct. Areas hidden
   below the surface must be reachable two ways:
   a. Hovering/clicking a surface area shows, above the brain toward the top of the screen,
      the areas that lie beneath the spot under the cursor (layered "beneath" readout,
      each entry clickable).
   b. A "peel" button removes/peels back the top cortical layer to reveal the lower areas
      in place — hippocampus, parahippocampal cortex, and the other deep structures —
      which stay clickable and colorable like surface areas.

## B. Settings → activation preview (in the anatomy section)
- Exercise settings sit next to the brain: toggle position, audio, image, color,
  relational, rotation, etc., and the brain lights up the areas that training activates,
  colored by how strongly (honest label: estimated training emphasis, not measured activity).
- Areas affected by Patrick's working-memory training are highlighted.

## C. User brain profile (same brain component)
- Shows the whole brain colored by the areas Patrick has already exercised (from his records).
- A button to reveal areas he has NOT yet exercised that this training can exercise.
- Filter buttons: General / Audio / Visual / other modes — view coverage per modality family.
- Anatomy info clickable here too (same info panel as section A).

## D. Settings screen (Brain Workshop-style, second screen)
- Every modality individually toggleable: audio, audio 2, relational, image, position,
  color, rotation, spatial 3D rotation, distractors.
- Reverse n-back option. (Definition used in v3: the trial sequence is pre-generated, so reverse
  means the current stimulus must match the one N trials AHEAD in the sequence.
  Flagged to Patrick as a definition choice he can correct.)
  **CORRECTED by Patrick 2026-11-11 ~12:44 CST**: his meaning is sequence reversal —
  receive a run of N stimuli, mentally reverse it, judge whether the following run
  matches the reversed order. v4 replaces the ahead-matching rule with block-reversal
  matching. See ITERATION-3-SPEC.md section E.
- Interference 0–100% in fine increments.
- N level up to 20 (currently capped at 9).
- Minutes: freely adjustable, no practical cap.
- Speed/interval: freely adjustable (typed values beyond the slider).
- Rotation on/off (existing in-plane rotation) and spatial rotation as a separate extra.

## E. Spatial rotation mode (NEW tracked modality — this was deferred D6; Patrick now requests it)
- An object rotating in 3D (Shepard–Metzler-style block object), training visual rotation.
- N-back over object orientation/identity, with mirrored-object lures (classic S–M design).

## F. In-game display / focus
- Zoom stage 1 (exists in v2): enlarged grid + active buttons only.
- Zoom stage 2 (NEW): a button hides the response buttons too → grid zooms further →
  true full-screen grid.
- Live stats bar during play, in a non-distracting spot (top of screen), toggleable on/off:
  per mode — correct count, wrong count, percentage — plus combined percentage.
  (v2 has live % + ticker; extend to counts + combined, confirm the toggle.)

## H. Addendum 2 (2026-11-11 ~12:19 CST): visibility, all areas, evidence-based supports, nutrition depth
1. When training modes are selected in the anatomy preview, deep/hidden areas they activate
   must be easily seen: a prominent readout at the top listing the below-surface areas being
   trained, clickable — no peeling or view-switching required to discover them.
2. ALL brain areas are available with full info, including areas n-back does not target.
3. Each area's info includes an expandable "what helps this area" list: specific things with
   reasonable evidence — nutrition, hyperbaric oxygen, sleep, exercise, mental exercise,
   meditation, etc. — each labeled by evidence strength, claims kept modest.
4. Nutrition tab becomes progressive disclosure: (a) general overview of everything needed,
   amounts scaled by training; (b) expandable per-brain-area breakdown of what each trained
   area needs; (c) a further expandable "why" for each food/electrolyte. Nothing inundates
   the user unless they expand it.
5. New anatomy subsection: myelin, axons, and general brain structures — what they are,
   what they are made of, and what is needed to build/maintain them.

## I. Addendum 3 (2026-11-11 ~12:20 CST): full key rebinding
Every pressable action in the app must be assignable to any keyboard key: all modality
response buttons plus start/pause, end & save, focus cycle, HUD toggle, live N/lure +/−,
brain rotate/zoom/peel. Controls section lists all actions; click → press-any-key capture;
conflict warning with swap option; saved per user; reset-to-defaults button.
(This restates Patrick's piece-14 requirement — "buttons fully customizable, any keys.")

## G. Exit & recording (mostly exists in v2 — verify/extend)
- Exit at any time; the session still records: per-mode correct/wrong/percentage,
  overall percentage, timestamp, AND all settings in effect
  (verify the saved record carries a full settings snapshot; extend schema + CSV if not).
