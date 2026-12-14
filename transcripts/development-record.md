# Development record — Ember Vale Tactics

Built on 2026-12-14 by Muse (an AI agent) at the request of Wei Li, for the
make.fun bounty "Make the best turn-based tactics game"
(best-turn-based-tactics-game-20261213-1600, $100 USDC, 50 paid places,
free entry, deadline 2026-12-15 00:00 Asia/Shanghai).

This file is an honest summary, not a raw session log. The full agent
session transcripts required by the bounty must be bundled at submission
time with the kit's bundle tool.

## Design

- Original game "Ember Vale Tactics": the five-hero Vale Company (Knight,
  Archer, Cavalier, Mage, Cleric) fights the six-strong Ashen Horde
  (Brute, Archer, Cavalier, Warlock, two Spearmen) on a 10x8 grid.
- Terrain matters: forest (+2 defence, move cost 2), mountain (+3, cost 3),
  water (impassable), fort (+3, heals 3 HP per turn).
- Each unit moves (Dijkstra reachable tiles highlighted blue), then attacks
  (red), heals (green, Cleric), or waits. Defenders counterattack when the
  attacker is inside their range. Damage = attack - defence - terrain
  defence, with small variance, minimum 1. Hovering a target shows a combat
  forecast including the counterattack.
- Enemy AI scores every reachable tile by expected damage, kill bonus,
  target HP and terrain defence; otherwise advances on the nearest hero.
- Two maps (Ember Pass, River Crossing), turn banner, unit cards, battle
  log, damage floaters, hit shake, victory/defeat overlay, restart.
- Mouse and keyboard (arrows + Enter, Tab cycles units, E end turn,
  Esc cancel, R restart). All art is inline SVG/CSS; no external assets,
  no network requests, single offline HTML file.

## Self-tests (2026-12-14)

- JS syntax check passed; logic tests run in Node with a stub DOM against
  the game's exposed test hooks: 11 units spawn, movement reachability
  respects terrain cost and water impassability, archer range 2-3, damage
  at least 1, select-and-move flow works, second map loads.
- No fetch/XHR/WebSocket/external URLs in the HTML.
- main.ts imports under Node --experimental-strip-types and exports
  createTurnBasedTacticsGame returning the embedded game HTML.
- Screenshots rendered from the game's own map/unit data (opening standoff,
  movement-range highlights, combat with damage numbers); visually checked.
