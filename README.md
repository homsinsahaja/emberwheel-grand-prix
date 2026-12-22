# Emberwheel Grand Prix

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/homsinsahaja/emberwheel-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/homsinsahaja/emberwheel-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original kart racer for the make.fun bounty
[Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

Eight karts, three laps, one volcanic island at golden hour. You start 4th on
the grid against Sinta, Bara, Laras, Raka, Nila, Dimas and Putri. Drift the
bends to charge a boost, grab the glowing item crates, and cross the
checkered line first.

## Play

Open `game/index.html` in desktop Chrome — no server, no network, no assets:
the whole game (canvas art, physics, AI, WebAudio synth sounds) is that one
file. Or serve the folder with any static HTTP server.

| Input | Action |
| --- | --- |
| `W A S D` / arrow keys | drive |
| `SHIFT` (hold, then release) | drift — release for a boost |
| `SPACE` / `E` / mouse click | use item |
| `P` / `ESC` | pause |
| `M` | mute |
| `ENTER` | start / race again |

## Items

Item crates line the circuit; trailing racers draw stronger items.

- 🌶 **Chili Boost** — a burst of flame and speed
- 🫧 **Bubble Shield** — blocks one spin-out
- ⭐ **Starfruit Peel** — dropped hazard that spins rivals
- 🧲 **Magnet Ring** — drags the kart ahead back while you surge
- ☄ **Comet Shot** — a homing comet that spins the kart it hits

## Features

- Spline circuit with curbs, chevrons, start gantry, grandstand, volcano,
  lighthouse, palms and a live minimap with every kart's position
- Countdown grid start, 3 laps, lap/position/timer HUD, standings strip,
  speedometer and drift-charge meter
- Arcade physics: drift slip, off-track slowdown, shoreline bounce,
  kart-to-kart contact, skid marks and particles
- Seven AI rivals with racing lines, curve braking, item use and gentle
  rubber-banding — competitive, but beatable
- Podium results with confetti and full standings, pause and restart
- Synthesised sound effects (countdown, pickup, boost, lap, finish)

## Layout

- `game/index.html` — the complete game, self-contained
- `main.ts` — Node 22 entry point: copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged
- `screenshots/` — four real 1280×720 renders (`shots.json` lists the
  deterministic `?shot=` scenes that produce them)
- `LICENSE` — MIT
