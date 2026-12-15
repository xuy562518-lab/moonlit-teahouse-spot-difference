# 月下茶馆找不同 · Moonlit Teahouse: Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/xuy562518-lab/moonlit-teahouse-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/xuy562518-lab/moonlit-teahouse-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

Entered in the make.fun bounty
[Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).

An original spot-the-difference game for the make.fun bounty
"Make the best spot the difference game". Two near-identical, hand-drawn
(canvas) teahouse scenes sit side by side — a moonlit courtyard with hanging
lanterns, a tea table with a steaming teapot, a cat on a cushion, bamboo and
a koi pond. Ten details differ between the pictures; tap a difference in
either picture to mark it with a red ring. A big counter always shows how
many differences remain.

## How to play

Open `game/index.html` in a desktop browser (or run `node serve.ts` and visit
http://localhost:8080). It also plays with touch on a phone.

- **Tap / click** a difference in either picture to mark it (+100, combo bonus).
- **Move** the mouse or finger for a magnifier lens.
- **Hint** （提示） pulses a gold ring around one unfound difference (−50, 3 per level).
- Wrong taps cost 30 points and count as misses.
- Three levels: 🌙 Moonlit, 🌅 Dawn, 🌧️ Rainy Night — each with its own set of
  10 differences drawn from a pool of 14 toggleable details (moon phase, sign
  character, lantern colour, cat, steam, cup count, curtain, clock, koi…).
- Keys: `H` hint · `R` restart · `1/2/3` choose level.

`?shot=cover|hint|dawn|rain` seeds the representative frames in
`screenshots/` through the game's own rendering.

## What's inside

- `game/index.html` — the whole game, one self-contained file: layered canvas
  scene (sky, moon, hills, pagoda, teahouse, deck, pond), animated lanterns,
  steam and water, WebAudio chimes, no network requests, no libraries.
- `main.ts` — the hand-in program (Node 22): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with the
  vendored make.fun library.
- `vendor/makefun-game.ts` — the bounty kit's library, copied unchanged.
- `screenshots/` — four real renders: moonlit level with 3 found / 7 left,
  a hint ring with 5 found, the dawn level, and the rainy-night level.
- `serve.ts` — a tiny static server for local play-testing.
- `shots.json` — the screenshot scenes and their file names.

## Run the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
