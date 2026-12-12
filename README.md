# EMBERLOOM — a roguelike deckbuilder

[![make.fun bounty](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ranstar04/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/ranstar04/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

The Hollow Moths ate every star but one, and it burns inside your lantern.
Climb the Ashen Stair, stitch fate into cards, and carry the ember past the
**Mother of Ash** — or be unwoven trying.

![Combat: hand, Lumen, and honest enemy intents](screenshots/1-combat.jpg)
![The branching map of rooms](screenshots/2-map.jpg)
![Draft a card after victory](screenshots/3-reward.jpg)
![Title screen](screenshots/4-menu.jpg)

## How to play

Open `game/index.html` in a desktop browser (or serve the folder with any
static server). No build step, no network requests — everything, including
the synthesized sound, lives in that one file.

- **Click a card**, then click a foe if it needs a target. Keys **1–9** play
  cards, **E** ends the turn, **D** opens your deck.
- You have **3 Lumen** (energy) per turn and draw 5 cards. Unplayed cards are
  discarded; the discard pile reshuffles into your deck.
- **Enemy intents never lie** — the badge above each foe shows exactly what it
  will do next: attack for X, buff, block, or dim your light.
- Status threads: **Block** absorbs damage, **Vulnerable** takes +50%,
  **Weak** deals −25%, **Burn** ticks down each enemy turn, plus Strength,
  Thorns, and Regen from powers.
- After each victory, **draft 1 of 3 cards** (or skip to stay lean). Climb a
  **branching map of 8 floors** — battles, elites with relics, hearths to rest
  or forge, a moth pedlar's shop, and strange omens — ending at the
  **Mother of Ash** boss. Die, and the pattern can be rewoven: every run is a
  fresh shuffle.

25 cards across attacks, skills, and powers (common → rare), 7 enemy kinds
with distinct intent patterns, 4 relics, a gold economy, seeded runs via
`?seed=N`, and a full win/lose/restart loop.

## Layout

- `game/index.html` — the complete game (HTML/CSS/JS, WebAudio synth SFX,
  animated ember background).
- `main.ts` — Node 22 entry program: copies `game/` + `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — real renders of the game in headless Chrome
  (`?shot=combat|map|reward|menu&seed=7`).

Built for the make.fun bounty
[Make the best roguelike deckbuilder game](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600).
New to make.fun? Join with my referral: https://make.fun/r/dn9c31df

MIT licensed — see [LICENSE](LICENSE).
