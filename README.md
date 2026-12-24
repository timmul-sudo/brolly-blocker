# Brolly Blocker

A windy-beach timing game for phones and desktop. Umbrellas tumble down the sand towards you: line up with each one, then block it just before it lands. Three misses and the sandcastle is gone.

## Controls

| | Move | Block |
|---|---|---|
| Phone | Drag anywhere | Block! button |
| Keyboard | Left/right arrows or A/D | Space or Enter |

## Running it

Everything is in `index.html`, with no build step. Open it in a browser, or host it with GitHub Pages (Settings > Pages > Deploy from a branch > `main`, `/ (root)`).

## Tuning

The constants near the top of the script set the difficulty: `HOLD` (how long the block lasts, in seconds), `REST` (recovery), `SHARP` (window for a timing bonus), `CLEAN` and `REACH` (how closely you must line up). `spawn()` sets how fast umbrellas arrive.
