# Coral Comet Grand Prix

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/tolezmani/coral-comet-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/tolezmani/coral-comet-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original top-down kart racer that plays offline in a desktop browser from a
single static file (`game/index.html`) — no network requests, no dependencies.
Built for the make.fun bounty
["Make the best kart racer game"](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

![Starting grid](screenshots/1-grid.jpg)
![Racing](screenshots/2-race.jpg)
![Item use](screenshots/3-items.jpg)
![Finish](screenshots/4-finish.jpg)

## How to play

Open `game/index.html` in Chrome and click **START RACE** (or press Enter).

- Drive: arrow keys or WASD
- Use item: SPACE or mouse click
- 8 karts (you + 7 AI rivals), 3 laps, live standings, lap counter, speedometer
- Item boxes grant a rocket boost, a shield, or an oil slick to drop behind you
- Off-road grass and sand slow you down; kerbs mark the track edge
- First across the chequered finish after lap 3 wins; results screen shows
  the full ranking and finish times, with a RACE AGAIN button

## Build

Requires Node.js 22.18 or later.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` via `buildDossier` from `vendor/makefun-game.ts`
(the make.fun kit library, unchanged).

## Design notes

- Track is a closed Catmull-Rom spline rendered as layered strokes (sand,
  grass, red/white kerbs, asphalt, centre dashes) on a tropical island.
- AI rivals follow the racing line with individual lane offsets and skill
  levels, mild rubber-banding, kart-to-kart bumps, and item use of their own.
- Progress, laps and positions come from unwrapped centreline indices, so
  shortcuts across the infield do not advance your lap.
- Tiny WebAudio synth for countdown, item and finish sounds.
- `?shot=grid|race|items|finish` URL parameters stage deterministic scenes
  for screenshots (renders of the game's own code).

## License

MIT — see `LICENSE`.
