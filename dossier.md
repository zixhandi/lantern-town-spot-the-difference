# Lantern Town — Spot the Difference (dossier)

Entry for the make.fun free bounty "Make the best spot the difference game"
(closes 2026-12-17 04:00 UTC).

## The game
An original mountain tea-town scene drawn entirely as inline SVG. Two
near-identical pictures sit side by side; the right one flips named
features (roof cat gone, 茶 sign repainted to 酒, a lantern dark, fruit
missing from the tree, smoke vanished…). Clicking a difference in either
picture rings it in red on both, updates Found/Remaining counters and a
progress bar, and names what changed. Wrong clicks shake the picture,
add a miss and +5 seconds. Three hints per level pulse a golden ring
around a remaining difference. A per-level timer and completion card
(time + misses) close the loop.

## Levels
1. Dawn at the Tea House — 8 differences
2. Dusk on the River — 9 differences
3. Lanterns at Night — 9 differences

## Tech
- Single self-contained `game/index.html` (~24 KB): inline CSS, JS and
  SVG art, zero network requests, zero external assets, plays offline
  in a desktop browser from its own files.
- Both pictures come from one scene function; difference hit-areas are
  the exact coordinates the flipped features are drawn at, so marking
  is precise.
- Keyboard play: arrow-key crosshair (Shift = fine), Enter/Space to
  mark, H for hint, 1–3 to jump levels.
- `main.ts` runs on Node 22+ as a local validator (prints level info,
  verifies the game file). MIT licensed.

## Screenshots
`screenshots/` holds 4 renders: start screen, and mid-game states for
all three levels showing ringed finds, several differences still
unfound, and the remaining counter. They were rendered from the game's
own SVG scene output because the build machine's headless Chromium was
unavailable; the page also ships `#shot-*` hashes for instant true
browser captures.
