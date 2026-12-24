# Lantern Vale — The Lantern Festival Adventure

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/poze123456/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/poze123456/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An original open-world exploration game built for the
[make.fun bounty "Make the best open world game"](https://make.fun/bounty/best-open-world-game-20261224-0000).
One single HTML file, fully offline, no build step, no assets and no network
requests: every tree, house and lantern is painted procedurally on a canvas
at runtime. The vale is rendered as a quiet isometric diorama — low-saturation
pastel geometry, soft shadows, a floating-island slab of land adrift in a
gradient sky, and a day–night cycle that gilds the rooftops at dusk and
lights every window and paper lantern after dark.

![Lantern Vale cover screenshot](screenshots/01-cover.jpg)

## The story

On the eve of the Lantern Festival, a gust of wind scattered the twelve
festival flames across the vale. As the Lantern Keeper's apprentice, you must
walk the roads, sail Mirror Lake, visit every landmark, gather the flames —
and light the Great Lantern at the hill shrine before the festival begins.

## The open world

One continuous, freely traversable valley (4400 × 3100 units) with eight
named landmarks joined by a pale road network, signposts and street lanterns:

- **Ember Village** — cottages, market stalls, the plaza well
- **Windmill Fields** — turning sails, wheat fields, grazing sheep
- **Mistral Peaks** — snow-capped mountains and a lonely cabin
- **Pinewood Forest** — dense pines and blossom trees
- **Lantern Shrine** — vermilion torii, lavender fields, the Great Lantern
- **Gull Harbor** — docks, sailboats and a boat you can actually sail
- **Mirror Lake** — ducks, sparkles and a flame drifting on the water
- **Beacon Point** — a striped lighthouse whose beam sweeps the lake at night

A river runs from the peaks through the village to the lake, crossed by a
wooden bridge on the shrine road. Five villagers wander their homes and will
chat with you (Elder Marigold, Fisher Tam, Shrine Keeper Yuna, Pip and
Merchant Sable). The HUD shows a quest panel with progress, a live minimap
with landmarks and the golden route to your nearest flame, a vale clock and
location banners as you arrive at each landmark.

## How to play

Open `game/index.html` in any desktop browser. That's it — or run
`node serve.ts` and open http://localhost:8080.

| Input | Action |
| --- | --- |
| WASD / arrow keys | Walk (hold Shift to run) |
| Mouse click | Walk to that spot |
| Mouse drag | Look around (Space recentres) |
| Mouse wheel | Zoom the camera |
| E | Talk, board / leave the boat, light the Great Lantern |
| T | Spin the vale clock forward |
| H | Help overlay |

## Quests

1. Gather the twelve scattered festival flames.
2. Visit all eight landmarks.
3. Light the Great Lantern at Lantern Shrine.

A full day–night cycle (about 18 real minutes) lights windows and street
lanterns at dusk, brings out fireflies and stars, and switches on the
lighthouse beam.

## Repository layout

- `game/index.html` — the whole game (~85 KB, zero dependencies)
- `screenshots/` — four real captures of the game (01 is the cover)
- `main.ts` — entry program: copies `game/` and `screenshots/` to `/output`
  and writes `dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — make.fun kit library, copied unmodified
- `serve.ts` — tiny local static server for trying the game

Canvas 2D with a true 2:1 isometric projection: a pre-rendered terrain
layer (meadow, roads, river and lake painted once in iso space) and a
depth-sorted painter list of faceted iso buildings, trees and figures, so
the keeper walks behind roofs and in front of trunks. WASD moves in screen
directions through the iso axes. The world is generated from a fixed seed,
so the vale is identical on every visit. Optional URL
presets (`?scene=cover|shrine|harbor|night`, plus `?x=&y=&zoom=&time=`) drop
the keeper at photogenic spots — used to take the screenshots. Normal play
needs no parameters.

## License

MIT — see `LICENSE`. All names, art, music cues and gameplay are original.
