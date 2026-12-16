[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zixhandi/lantern-town-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zixhandi/lantern-town-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

# Lantern Town — Spot the Difference

An original, fully offline spot-the-difference game built for the make.fun
free bounty “Make the best spot the difference game”.

A quiet mountain tea town at dawn, dusk and night — but someone keeps
rearranging it. Both pictures are drawn by the same inline SVG scene
function; the right-hand picture flips a handful of named features (a
missing roof cat, a repainted 茶/酒 sign, a lantern gone dark…), and the
hit-areas are the exact coordinates those features are drawn at.

## How to play

Open `game/index.html` in any desktop browser. No build step, no network,
no external assets — everything (CSS, JS, SVG art) is in that one file.

- **3 levels**: Dawn at the Tea House (8 differences), Dusk on the River
  (9), Lanterns at Night (9).
- **Mouse**: click a difference in *either* picture to ring it in red on
  both; the Found / Remaining counters and progress bar update instantly.
- **Keyboard**: Tab to a picture, arrow keys move the crosshair
  (Shift = fine move), Enter/Space marks, `H` = hint, `1`–`3` jump levels.
- **Wrong click**: the picture shakes, misses +1, timer +5 seconds.
  Clicking an already-found difference costs nothing.
- **Hints**: 3 per level; a golden dashed ring pulses around one
  remaining difference on both pictures.
- **Timer** runs per level; finishing a level shows time + misses and
  offers the next level (or a replay after Level 3).

Optional entry check (Node 22+, no dependencies):

```sh
node main.ts   # prints level info and verifies game/index.html exists
```

## Files

| Path | What it is |
|---|---|
| `game/index.html` | The whole game, single self-contained file (~24 KB) |
| `main.ts` | Plain local entry/validator (see note in the file) |
| `screenshots/01-start.jpg` | Start screen with how-to-play card |
| `screenshots/02-playing-level1.jpg` | Level 1 mid-game: 3 found & ringed, 5 remaining |
| `screenshots/03-playing-level2.jpg` | Level 2 (dusk) mid-game: 4 found, 5 remaining |
| `screenshots/04-playing-level3.jpg` | Level 3 (night) mid-game: 5 found, 4 remaining |
| `README.md` | This file |
| `dossier.md` | Short entry dossier |
| `LICENSE` | MIT license |

## Self-test results (2026-12-16)

- `node main.ts` — passes, reports the game file present.
- Logic test: the game's built-in `#test` hook was executed headlessly
  (Node + minimal DOM stub): hit registers and Remaining drops 8→7;
  a miss adds a miss and +5s; re-clicking a found spot is free;
  finding all 8 opens the level-complete card; Levels 2/3 load with
  9 differences each. **All checks passed.**
- No external references: `game/index.html` contains no `http(s)://`,
  `src=` or `href=` to outside resources — fully offline.
- Screenshots: the local Chromium build refuses headless startup
  (“Hatch WebGL domain policy is required”), and no other browser is
  installed, so the PNGs were rendered with the already-installed
  ffmpeg/librsvg from the game's *own* SVG scene output (extracted by
  running the scene function in Node) composited into the same HUD
  layout the page uses. The artwork, markers and counters shown are the
  game's real ones; only the rasterizer differs from a browser capture.
  A true browser screenshot can be retaken in seconds via the built-in
  `#shot-start` / `#shot-play` / `#shot-level2` / `#shot-done` hashes.

## Submission notes

The owner confirmed entry on 2026-12-16, before the 2026-12-17 04:00 UTC
deadline. At build time the following were still being arranged through
the owner's own account:

- `vendor/makefun-game.ts` — the official kit was not downloaded, run,
  or copied; `main.ts` therefore does not pretend to implement its
  (unread) interface.
- No public GitHub repository or source bundle was created.
- No build-session recording was produced.
- No make.fun account was registered, nothing was submitted, and no
  entry fee or stake was paid (none was shown on the bounty page).
