# velmara-hollow-moon-card-duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/demung973/velmara-hollow-moon-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/demung973/velmara-hollow-moon-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**VELMARA — Court of the Hollow Moon** is a complete lane-duel card game that plays offline in a desktop browser from its own files. Five courtiers guard an empty throne beneath a hollow moon: Mira the Mothkeeper, Brother Silt of the Drowned Stair, the Thorn Abbess, the Prince of Static, and Velmara herself. You duel them one chapter at a time with a deck that grows — after every victory you draft one of three powerful cards into your collection.

Twenty-four original cards across four suits (Ember, Tide, Thorn, Astral), each illustrated in code as procedural tarot-style SVG — no image files, no libraries, no network requests. Creatures with Swift, Guard and Venom keywords, targeted spells, shields, freezing, rallying and healing, an AI rival that plays its hand, respects Guards, trades into killable creatures and races your health when it smells blood. The signature **Confluence** rule rewards playing two cards of the same suit in one turn with bonus energy and a drawn card, so comebacks are always one good hand away. Synthesized WebAudio sound effects, a twinkling starfield, floating damage numbers, keyboard play (1–7, Space, Esc), and a full campaign with draft rewards and a victory throne screen.

## How to play

- Click a card in your hand, then a glowing lane (creatures) or a red target (spells). Cards cost energy, which refills and grows each round.
- Click a glowing creature to attack an enemy creature or the rival's portrait. Guard creatures must be struck first; Swift creatures strike the turn they arrive; Venom bites for 2 every dawn.
- Play two cards of one suit in a turn for a **Confluence**: +1 energy and draw a card.
- Beat all five courtiers to claim the throne.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 — or just open game/index.html in a browser
```

To build the make.fun hand-in output:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
