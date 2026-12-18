# 🌙 Moonpetal Duel

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Gavin-Ke/moonpetal-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Gavin-Ke/moonpetal-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

An original star-garden **card duel** in **one static HTML file** — no build
step, no network, no external assets. Open `game/index.html` in a desktop
browser and play.

You are the Star-Gardener. Three rivals drift into your garden one by one —
**Pip the Firefly**, **Madame Moth**, and **The Paper Moon** — each with a
face-down hand, a visible life total, and a telegraphed **intent** you must
play around. Beat all three to win the Moonpetal Crown.

## How to play

| Input | Action |
|---|---|
| Click a card / keys 1–5 | Play that card |
| Space / End Turn button | End your turn (the rival acts on their intent) |
| R | Restart the duel |
| M | Mute |

- **☾ Moon-energy:** 3 per turn; every card shows its cost in the gold coin.
- **Four suits** — ★ Star, ☾ Moon, ❀ Bloom, ♨ Ember — with readable values:
  attacks (⚔), shields (🛡), heals (♥) and draws (🃏), 27-card deck, 14 designs.
- **Harmony ✦:** chain cards of the same suit in one turn and each further
  attack hits +1 harder per chain link. Sequencing your hand is the game.
- **Burn 🔥:** Ember cards set rivals smouldering for damage each turn.
- **Intent:** the rival's next move is always shown — strike, guard, or
  moonfire — so a shield played at the right moment is a real decision.
- Win and loss screens report turns, life left and duel score; victory
  advances you to the next rival.

## Tech notes

- Single file: `game/index.html` (inline CSS/JS, canvas starfield,
  synthesised WebAudio effects, emoji-and-gradient card art, zero requests).
- Desktop-first layout (1280×800 logical), keyboard + mouse.
- Screenshot staging: append `?shot=1` title, `?shot=2` mid-duel,
  `?shot=3` victory, `?shot=4` defeat.

## License

MIT — see `LICENSE`. All names, cards, rivals and code are original.
