# ninth-bell-deckbuilder

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yux068146-jpg/ninth-bell-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yux068146-jpg/ninth-bell-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Ashes of the Ninth Bell is a complete roguelike deckbuilder in one offline page. Choose a branching route through nine ash-black rooms, read enemy intents, spend three energy each turn, draft cards and relics, and defeat the Bellkeeper at the summit.

## How to play

- Pick a reachable room on the tower map: battle, elite, rest, shop, event, then the boss.
- In battle you draw five cards and receive three energy each turn.
- Click cards to attack, block, draw, poison, heal, gain Strength or Thorns, and build combos.
- Enemies display their next intent before acting, including multi-hit attacks, blocks, buffs and poison curses.
- Winning offers one of three cards. Elites also grant a relic.
- Rests heal, forge or thin the deck; shops sell cards; events trade health, gold, cards and relics.
- Death ends the run. Defeating the Bellkeeper completes it.

## What makes it worth playing

The whole roguelike loop is present and readable: a branching room map, deck/hand/discard piles, an energy counter, enemy intents, card drafting, relics, shops, rests, events, elites and a boss. Fourteen original cards support direct damage, poison, thorns, draw engines and defensive builds without hiding the rules.

## How to reproduce the screenshots

Serve the game locally, then open these deterministic scenes in desktop Chrome:

- `http://localhost:8080/?seed=42&shot=map` — the branching tower map, relics and current deck.
- `http://localhost:8080/?seed=42&shot=battle` — a mid-battle hand with energy, piles, block, poison and enemy intent.
- `http://localhost:8080/?seed=42&shot=reward` — the three-card draft after an elite victory.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in desktop Chrome. No build step and no network requests: the complete game is `game/index.html`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
