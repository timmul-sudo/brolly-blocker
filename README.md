# Brolly Blocker

A windy-beach timing game for phones and desktop. Umbrellas tumble down the sand towards you: line up with each one, then drop to one knee and block it just before it lands. Now and then it's a beach ball instead, which can't be blocked, so dodge it. Three slips and the sandcastle is gone.

## Controls

| | Move | Block |
|---|---|---|
| Phone | Drag anywhere | Block! button |
| Keyboard | Left/right arrows or A/D | Space or Enter |

## Running it

Everything is in `index.html`, with no build step. Open it in a browser, or host it with GitHub Pages (Settings > Pages > Deploy from a branch > `main`, `/ (root)`).

## Tuning

The constants near the top of the script set the difficulty: `HOLD` (how long the block lasts, in seconds), `REST` (recovery), `SHARP` (window for a timing bonus), `CLEAN` and `REACH` (how closely you must line up). `BONK` is how close a beach ball has to be to hit you. `spawn()` sets how fast things arrive and how often a ball turns up.
