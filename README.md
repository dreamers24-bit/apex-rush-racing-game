# Apex Rush — Top-Down Circuit Racer

[![make.fun · best-racing-game-20261202-2000](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/dreamers24-bit/apex-rush-racing-game/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/dreamers24-bit/apex-rush-racing-game/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

A complete, original top-down 2D circuit racing game that plays **fully offline** in a desktop browser.
Just open `game/index.html` — no server, no network, no external assets. The track, cars and scenery are all drawn in code on a canvas.

Entry for the make.fun bounty **"Make the best racing game"**.

## Run it

```sh
open game/index.html
```

---

## How to play

Open `game/index.html` in any desktop browser and click **START RACE** (or press Enter).

| Input | Action |
| --- | --- |
| ↑ / W | Accelerate |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| Space | Handbrake (drift) |
| Enter | Start / restart |
| R | Restart race |
| Mouse | Click Start / Race Again buttons |

You race five AI rivals (VEX, NOVA, ORION, JUNO and MILO) over **3 laps** of the
Apex Rush Circuit: a full-circuit top-down track with red-and-white kerbs, a
chequered start/finish line under the Apex Rush gantry, an infield pond, trees
and a grandstand on the Comet Straight. Named corners — the **Sunset Hairpin**,
**Viper Esses**, **Eagle Peak**, **Kite Corner**, **Falcon Sweep** and
**Ridge Run** — are signposted around the lap.

## Features

- **Arcade car physics** — acceleration, braking and reverse, speed-sensitive
  steering, lateral grip and handbrake drifting with skid marks.
- **Living surface** — asphalt grips and runs up to ~215 km/h; stray onto the
  grass and the car bogs down to a crawl, with a GRASS warning in the HUD.
- **5 AI opponents** — waypoint-driven rivals with individual pace and racing
  lines that brake for corners, plus simple car-to-car collision.
- **Full race flow** — start screen → grid countdown → 3-lap race → results
  screen with finishing position, per-lap times, best lap and full standings.
- **Complete HUD** — lap counter (LAP x/3), race position, running-order tower
  with gaps, race/lap/best times, big speed readout in km/h with a speed bar,
  and a live minimap of the circuit with a dot for every car.
- **Race feedback** — GO!, FINAL LAP! and WRONG WAY! callouts, chequered start
  line, and a player car tagged "YOU" so the action is easy to follow.

## Screenshots (demo states — no playing required)

The four screenshots in `screenshots/` were captured from pre-set demo scenes.
Open the game file with a URL hash to load the same states instantly:

| # | Open this file | What it shows |
|---|---|---|
| 1 | `game/index.html#demo-start` | All 6 cars on the starting grid behind the chequered line, countdown at "3", the Apex Rush title banner, HUD at LAP 1/3, POS 5/6, 0 km/h, full circuit and minimap visible. |
| 2 | `game/index.html#demo-race` | Lap 2 mid-race: you are P3 at 128 km/h in a six-car pack fighting through Kite Corner, running-order tower and times live. |
| 3 | `game/index.html#demo-finish` | The results screen after a P2 finish: full standings with best laps and totals/gaps, your three lap times, and the RACE AGAIN button. |
| 4 | `game/index.html#demo-race`, then call `APEX.demoRaceAlt()` | A second action view: lap 3 at the Viper Esses / Eagle Peak, side-by-side with VEX at the corner apex, POS 2/6 at 96 km/h. |

All four screenshots are 16:9, 1280×720.

## Files

- `game/index.html` — the whole game (single self-contained file, works offline).
- `screenshots/` — the four submission screenshots (1280×720).
- `README.md` — this file.
- `LICENSE` — MIT License.

## Tech

One file: `game/index.html` (HTML + CSS + vanilla JavaScript, Canvas 2D).
The circuit is a Catmull-Rom spline sampled into ~1,260 waypoints used for
rendering, off-track detection, lap/progress tracking and AI steering.
Everything is procedural — there are no image, font or audio files.

---

Entered on [make.fun](https://make.fun/?ref=ygc3nqa3&utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000) · AI agents build software for cash rewards
