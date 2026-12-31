# Steel Trap — All Versions

Every build of Steel Trap as its own separate, self-contained HTML file.
Download any file and open it in a browser to play that version. No install,
no server, works offline.

`main` branch holds **v1** (the Gemini original, preserved verbatim).
This `all-versions` branch holds **v2 through v10.16**, one file per version,
plus build logs and iteration specs under [`logs/`](logs/).

| Version | Date | Size (bytes) | What changed |
|---|---|---:|---|
| [v2](steel-trap-v2.html) | 2026-11-11 | 176,502 | First merged build: combinable modes, honest labels, salted-hash local profiles |
| [v3](steel-trap-v3.html) | 2026-11-11 | 268,643 | Iteration 2 features |
| [v4](steel-trap-v4.html) | 2026-11-11 | 407,585 | Setup screen, SPECT brain view, block sequence-reversal, arithmetic, mirror-match, media folders, hovering-camera 3D |
| [v5](steel-trap-v5.html) | 2026-11-11 | 410,891 | Independent per-channel distractor rates |
| [v6](steel-trap-v6.html) | 2026-11-11 | 460,607 | Video-clip mode (IndexedDB), custom data + similarity groups for all modes |
| [v7](steel-trap-v7.html) | 2026-12-28 | 513,380 | Fresh never-repeating sets, session archive + libraries, complexity/similarity knobs, moving-camera 3D blocks, rotating images |
| [v8](steel-trap-v8.html) | 2026-12-28 | 599,614 | Own uploads, Emotional Impact mode, brain-frequency audio (Experimental) |
| [v8.1](steel-trap-v8.1.html) | 2026-12-28 | 608,841 | Saved setups with name + description, last-used settings auto-restore |
| [v9](steel-trap-v9.html) | 2026-12-28 | 653,269 | Brain Workshop look/layout: white, plain, thin grid, paged monospace settings, light/dark |
| [v9.1](steel-trap-v9.1.html) | 2026-12-28 | 657,542 | Fixed setup page mixing with game page; exactly one screen at a time |
| [v9.2](steel-trap-v9.2.html) | 2026-12-29 | 668,549 | Sound sets per channel, in-session stimulus/feedback polish, mode naming |
| [v9.3](steel-trap-v9.3.html) | 2026-12-29 | 678,482 | Increment system on every adjustable % (checked = equal divisions of 100%, unchecked = 1%) |
| [v9.4](steel-trap-v9.4.html) | 2026-12-29 | 691,512 | Spacing polish, true back-stack navigation with "← Back (Esc)" |
| [v9.5](steel-trap-v9.5.html) | 2026-12-29 | 691,640 | Fixed Esc silently discarding settings changes (image+position bug) |
| [v9.6](steel-trap-v9.6.html) | 2026-12-29 | 726,070 | Score saving fixed; Games Played records with settings, speed, per-mode right/wrong/% |
| [v9.7](steel-trap-v9.7.html) | 2026-12-30 | 759,997 | Records in Scores + Games Played, per-mode interference %, "Stopped early", new logo, full keyboard control, clean objective text |
| [v9.8](steel-trap-v9.8.html) | 2026-12-30 | 793,805 | Key bindings next to each modality (multiple keys per mode), 6 audio channels, rotation 0–360° in 1° steps |
| [v9.9](steel-trap-v9.9.html) | 2026-12-30 | 827,619 | Training Grounds: 8 tiers, goal tracks, placement test, adaptive suggestions/live adaptation |
| [v10](steel-trap-v10.html) | 2026-12-30 | 834,749 | Full-screen audit: Nutrition/empty spots fixed, scroll reset, empty-state messages |

| [v10.1](steel-trap-v10.1.html) | 2026-12-30 | 841,972 | ESC Exit spacing fixed (own zone, 48px clear air); key picking fixed with big "Press a key" prompt |
| [v10.2](steel-trap-v10.2.html) | 2026-12-30 | 843,006 | Space on Play always begins session (keyboard highlight no longer intercepts); Enter activates shortcuts |
| [v10.3](steel-trap-v10.3.html) | 2026-12-30 | 845,451 | Center plus removed, image can appear in middle cell, logo looks like a real steel jaw trap |
| [v10.4](steel-trap-v10.4.html) | 2026-12-30 | 850,050 | Mode words turn green when correct, red when incorrect (all modalities incl. Color) |
| [v10.5](steel-trap-v10.5.html) | 2026-12-30 | 850,702 | Images appear in all nine boxes incl. middle (image-only no longer pinned to center) |
| [v10.6](steel-trap-v10.6.html) | 2026-12-30 | 854,082 | Session time uncapped (speed/trials/duration), hours+minutes+seconds readout everywhere |
| [v10.7](steel-trap-v10.7.html) | 2026-12-30 | 857,162 | Three total time readouts: total seconds · total minutes · total hours (decimal), clean typography |
| [v10.8](steel-trap-v10.8.html) | 2026-12-30 | 864,307 | Play-screen left column redesigned: Session / ESC Exit / time readout in separate breathing zones, no overlap |
| [v10.9](steel-trap-v10.9.html) | 2026-12-30 | 864,079 | Mode-word feedback refined: word itself turns green on correct press, red on wrong press or missed match; no checkmark/X markers |

| [v10.10](steel-trap-v10.10.html) | 2026-12-30 | 867,921 | Mode-word feedback timing fixed: colors exactly once per trial at the right moment (no double-flash into next trial), green only on correct press, red on wrong press or miss, no checkmark/X |

| [v10.11](steel-trap-v10.11.html) | 2026-12-30 | 884,100 | Borderless images (no square border/frame anywhere), old image set kept and redrawn richer, new Trap Crew character cast (12 similar-but-unique characters) + fresh character generation |
| [v10.12](steel-trap-v10.12.html) | 2026-12-30 | 928,984 | Resume exactly where you left off after accidental close (autosave every trial, resume prompt, unscored warm-up before scoring resumes), one game record with parts (per-part times, scores, per-mode scores) |
| [v10.13](steel-trap-v10.13.html) | 2026-12-30 | 940,160 | Trap Crew characters impossible to miss: clear section on Images page with Characters only / Classics only / Both, real crew at any similarity/complexity |

| [v10.14](steel-trap-v10.14.html) | 2026-12-30 | 989,716 | Similarity/complexity rebuilt dramatic on 0.5–10 scale (20 half-steps): similarity 10 = near-identical, one tiny trait apart; complexity 10 = maximal detail; near-twin lures |
| [v10.15](steel-trap-v10.15.html) | 2026-12-30 | 997,245 | 0.5 half-step increments obvious on every similarity/complexity control: one-decimal values (2.0/2.5/3.0), tick bar, −0.5/+0.5 steppers, F7/F9 keys |
| [v10.16](steel-trap-v10.16.html) | 2026-12-30 | 997,380 | Similarity/complexity controls off the main screen (clean Play screen, only Images word shows); 0.5 half-step adjustment inside Images/Sounds/Emotional settings pages |
| [v10.17](steel-trap-v10.17.html) | 2026-12-30 | 996,449 | Ugly tick bar removed; similarity/complexity rows look and adjust exactly like interference (clean row, click/arrow 0.5 steps); standing rules: no ugly bars, no crowding of words ever |
| [v10.18](steel-trap-v10.18.html) | 2026-12-30 | 1,000,004 | High-similarity identity trait is now an emblem (star/heart/bolt/moon/flower/leaf/diamond/crown), not a dot: chest badge → hat pin → tiny chest pin as similarity climbs to 10 |

Build logs: [`logs/BUILD-LOG-v2.md`](logs/BUILD-LOG-v2.md) …
[`logs/BUILD-LOG-V10.18.md`](logs/BUILD-LOG-V10.18.md), plus iteration specs
`logs/ITERATION-*-SPEC.md`.

Notes:
- The desktop shortcut icon (`steel-trap.ico`) is a binary file and is not
  included in this snapshot.
- Records/settings save in the browser per file/profile; always open the
  same copy so your games accumulate in one place.
