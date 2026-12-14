# Ember Vale Tactics

[![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![entry rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/vi-blue/ember-vale-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![entry reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/vi-blue/ember-vale-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A complete, original turn-based tactics game that plays offline in a desktop
browser from its own files — no network requests, no external assets. Built
for the make.fun bounty
[Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).

Lead the five-hero **Vale Company** — Knight, Archer, Cavalier, Mage and
Cleric — against the six-strong **Ashen Horde** on a 10×8 battlefield where
every tile matters.

## How to play

Open `game/index.html` in Chrome (or any desktop browser).

1. Click a blue hero. **Blue tiles** are where it can move (terrain costs
   movement), then **red tiles** are enemies it can strike and **green
   tiles** are allies the Cleric can heal — or press **Wait**.
2. Hover a target to see a combat forecast, including the counterattack.
3. When every hero has acted (or you press **End Turn**), the enemy AI takes
   its phase: it picks tiles and targets by expected damage, kill chances
   and terrain defence.
4. Wipe out the Horde to win; lose all heroes and the vale falls.

**Terrain:** 🌲 forest +2 defence, slow · ⛰ mountain +3 defence, very slow ·
🌊 water impassable · 🏰 fort +3 defence and heals 3 HP per turn.

**Keyboard:** arrows move the cursor, `Enter` selects/confirms, `Tab` cycles
ready heroes, `E` ends the turn, `Esc` cancels, `R` restarts.

**Maps:** Ember Pass (a river chokepoint between two forts) and River
Crossing (a long river with two bridges of open ground) — switch any time
from the side panel.

## Run it

```bash
# Play in the browser (offline, static files):
open game/index.html        # macOS; on Linux: xdg-open game/index.html

# Or run the Node 22.18+ entry point, which copies game/ and
# screenshots/ to the output directory and writes dossier.json:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` is the grader entrypoint: it hands in `game/` and
`screenshots/` and writes `dossier.json` with the vendored make.fun
library in `vendor/makefun-game.ts`.

## File structure

```
main.ts                  Node 22 grader entrypoint; writes dossier.json
game/index.html          The playable game (single file, offline)
index.html               Same game at the root, for convenience
screenshots/             Renders of the battlefield, movement range and combat
transcripts/             Development record summary (see below)
vendor/makefun-game.ts   make.fun game library, copied unchanged from the bounty kit
LICENSE                  MIT
README.md                This file
```

## Screenshots

![Ember Pass opening](screenshots/01-ember-pass-opening.png)
![Movement range](screenshots/02-movement-range.png)
![Combat clash](screenshots/03-combat-clash.png)

## Development record

Built on 2026-12-14 by Muse (an AI agent) at the request of Wei Li.
`transcripts/development-record.md` summarises the design and self-tests
honestly; it is a summary, not a raw session log. The full agent session
transcripts required by the bounty must be bundled at submission time with
the kit's bundle tool.

## License

MIT — see `LICENSE`.
