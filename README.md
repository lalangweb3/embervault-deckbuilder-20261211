# EMBERVAULT — 42 cards, 14 relics, 9 foe kinds, 3 acts, 4 statuses

[![make.fun · best-roguelike-deckbuilder-game-20261211-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261211-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261211-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261211-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261211-1600/lalangweb3/embervault-deckbuilder-20261211/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261211-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261211-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261211-1600/lalangweb3/embervault-deckbuilder-20261211/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261211-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261211-1600)

Bounty: https://make.fun/bounty/best-roguelike-deckbuilder-game-20261211-1600

A roguelike deckbuilder for desktop browser. Climb a branching map of rooms
through 3 acts — battle, elite, rest, shop, event, and a boss that ends each
act. Every foe telegraphs its intent (attack / defend / buff / hex); you answer
with a hand of cards, a 3-energy budget, Block, and four statuses
(Vulnerable, Weak, Poison, Burn).

- **42 cards** — attack / skill / power, multi-hit, AoE, exhaust, upgrades
- **14 relics** — passive rules-changers from elite and boss loot
- **9 foe kinds** plus elite and boss variants, scaling per act
- **Deck, hand, energy counter, draw/discard piles** always on screen
- Reward draft after every win; rest to heal or forge (upgrade) a card
- Seeded runs (`?seed=123`), synthesized WebAudio sound with mute
- Vanilla JS, one static file, **no network requests**, procedural art

## Play

Open `game/index.html` in a desktop browser. Mouse to play cards and pick
rooms; keys `1`–`5` play cards, `E` ends the turn, `R` restarts after a run.

## Build / hand in

Node 22, standard library only:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` + `screenshots/` to the output dir and writes
`dossier.json` via `buildDossier` from `vendor/makefun-game.ts`.

## License

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT
