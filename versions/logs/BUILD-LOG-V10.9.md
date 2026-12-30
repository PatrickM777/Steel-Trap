# Steel Trap v10.9 — Build Log

**Date:** 2026-12-30
**File:** `steel-trap.html` — 864,079 bytes (v10.8: 864,307), single file, offline, same `steeltrap_*` keys, all features retained. Not pushed to GitHub.

## Patrick's clarification
Mode names turn green ONLY when he presses the match key and is correct (press L, audio correct → word "audio" green). Mismatch press → word red. No press and miss → word red. "No need for a checkmark. Just make word turn green... no X just make word turn red. Same for all mode words."

## Change
Semantics already matched (v10.4: first press judged immediately HIT/FA; MISS at trial end; correct rejection neutral; warm-up presses blue). Removed the extras:
- ✓ / ✗ `::after` markers deleted entirely
- Underline removed
- Bold removed from green/red states — word color alone
- Comment updated to state exact semantics

Diff vs v10.8 is only those CSS lines. (The ✓/✗ in the post-session score summary line are counts, not mode-word labels — untouched.)

## Validation
- `node --check` clean on all 5 script blocks
- jsdom 10/10, zero page errors: labels present (audio/color/aud6), no marker characters in labels, audio correct press → word green `rgb(23,138,60)`, no underline, image mismatch press → word red `rgb(210,59,59)`, independent simultaneously, color no-press miss → red, correct rejection neutral, aud6 green, resets to neutral after ~0.9s hold
- Toggle `cfg-word-feedback` default ON, persisted (unchanged)

## Partial
Exact shades/hold feel on Patrick's screen is his play-test call.
