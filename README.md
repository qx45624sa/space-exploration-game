# Starfall Survey — Chart the Kestrel System

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/qx45624sa/space-exploration-game/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/qx45624sa/space-exploration-game/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

An original 2D space exploration game for the make.fun bounty
“Make the best space exploration game” (https://make.fun/bounty/best-space-exploration-game-20261204-1200).

## Play

Open `game/index.html` in a desktop browser (Chrome recommended), or serve
`game/` with any static server. One self-contained file — no network requests,
works fully offline.

- **Enter** — launch · **WASD / arrows** — thrust · **Space** — brake
- **E** — harvest a scanned world · **P** — pause · **R** — restart · **M** — sound on/off
- Click the on-screen buttons works too.

## The game

You fly the survey ship SV Kestrel through the Kestrel system: 7 destinations
worth reaching — home station Helios Gate, desert world Aurelia, ice moon
Thalassa, volcanic Pyre, garden world Verdant, the derelict ark SS Meridian,
and the anomaly called The Shimmer.

- Drift close to a world to scan it: scanning charts it in the discovery log
  (+1,000 pts, +15 data each).
- Harvest ore, ice, crystals, biosamples and data cores from scanned worlds,
  then sell the cargo at Helios Gate for credits.
- Fuel burns on thrust and runs out — refuel at the Gate, and watch the
  low-fuel warning.
- Asteroids and hard planet impacts damage the hull; docking repairs it.
- Chart all 7 destinations, then dock at Helios Gate to complete the mission.
  Score = discoveries + cargo sales + data + a time bonus.
- HUD: fuel and hull bars, cargo and credit figures, mission clock, discovery
  log, and a live minimap of the whole system. Synthesised scan/harvest
  audio via WebAudio (no audio files).

![Title screen](screenshots/1-title.jpg)
![Exploring — scanning Pyre](screenshots/2-exploring.jpg)
![Harvest on Aurelia](screenshots/3-harvest.jpg)
![Mission complete](screenshots/4-complete.jpg)

## Files

- `game/index.html` — the whole game (HTML + CSS + JS, ~36 KB)
- `screenshots/` — 4 real renders from headless-Chrome play-tests
- `main.ts` — hands the game in (Node 22, standard library only)
- `vendor/makefun-game.ts` — the kit's dossier library, verbatim

## Verification (2026-12-04, headless Chromium + Playwright)

- `node --check` on the game script: OK. Zero external references / network
  requests (page `request` listener confirmed), zero console errors.
- Title → Enter → playing; thrust moves the ship (verified position change,
  fuel drains while thrusting).
- Flying to Aurelia and holding position scans it: discovered 1/7, score 1,000,
  discovery log entry written. Pressing E harvests +10 ore (score 1,050).
- Pause/resume verified. Win path verified: all 7 charted + docking at
  Helios Gate → “MISSION COMPLETE”, score 8,480 in the test flight.
- `main.ts` run twice writes byte-identical output (dossier.json + game +
  screenshots compared).

## License

MIT — see `LICENSE`.
