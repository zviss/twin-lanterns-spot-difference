# Twin Lanterns — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zviss/twin-lanterns-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zviss/twin-lanterns-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

Two pictures. Seven lies. Six hand-painted-in-code scenes — a harbor at
dusk, a snowy mountain cabin, a night market, a forest camp, city rooftops
at dawn, and a coral reef — each drawn twice from the same procedural
canvas code, with seven differences hidden in the twin. Ring a difference
in either picture and it is marked in both, with a counter of how many
still hide. Quick finds chain into a combo, misses cost points, three
hints per scene pulse around one you missed, and a magnifying lens follows
your mouse for close inspection. Finish a scene for up to three stars;
progress is saved between visits. Every sound is synthesised with
WebAudio — there are no assets and no network requests.

## Play

Open `game/index.html` in a desktop browser (or serve `game/` with any
static server). Click or tap a difference in either picture, or move the
magnifier with the arrow keys and press Enter (Tab swaps pictures).
H for a hint, N for the next scene, R to restart, Esc for the scene list,
M to mute. Number keys 1–6 jump straight to a scene from the menu.

## Run it (the make.fun entrypoint)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun game library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
