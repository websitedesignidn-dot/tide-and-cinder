# tide-and-cinder

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/websitedesignidn-dot/tide-and-cinder/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/websitedesignidn-dot/tide-and-cinder/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Tide & Cinder** is an original elemental lane-duel card game. Play cards from your hand into three lanes against Captain Brine, an AI rival. Each lane has a rotating elemental tide: matching its suit grants +2 power. Pairing the same suit across your lanes triggers a kindred combo (+1 each, +2 for a trio), and the suit wheel (Ember > Leaf > Stone > Wave > Ember) grants +2 when your card beats the opposing card's suit. Win a lane and you deal the power difference as damage. Both captains start at 30 life; sink Brine to 0, or lead after 8 rounds. Cards carry big readable power and energy-cost numbers, four colour-and-shape-coded suits (Ember ▲, Wave ●, Leaf ◆, Stone ⬢), and abilities — Draw, Mend, Guard, Surge. Keyboard (1–5 select, Q/W/E play, Space to clash, R restart, M mute) and mouse both work; sound is WebAudio oscillator blips with no audio files. The game is static files under `game/` and plays offline in desktop Chrome with zero network requests; `?seed=N` makes a match deterministic.

## Run it

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080 in a desktop browser
```

To produce the make.fun hand-in output (copies `game/` and `screenshots/` and writes `dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=6znvc008&utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
