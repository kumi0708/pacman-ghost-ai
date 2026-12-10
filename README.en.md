# Pac-Man Ghost AI

[日本語](README.md) | **English**

A learning-oriented recreation of the ghost AI from the original 1980 arcade *Pac-Man* (the target-tile method), built as a **single HTML + Canvas file**. No build step, no dependencies — it runs in any browser.

All four ghosts roam the same maze. The only thing that differs is **how each one picks its target tile**, and that alone produces four distinct personalities: direct chase, ambush, pincer attack, and shy retreat. You can draw a line from every ghost to its target tile, so you can watch the AI's decisions while you play.

**▶ [Play in your browser](https://kumi0708.github.io/pacman-ghost-ai/)**

![Gameplay. Dashed lines show each ghost's line to its target tile](docs/screenshot.jpg)

The dashed lines connect each ghost to its target tile. (The screenshot was taken during Scatter, when every ghost heads for its own corner.) During Chase, Inky also gets a small square marking its "two tiles ahead" pivot point.

## Contents

- [Features](#features)
- [How to play](#how-to-play)
- [Game rules](#game-rules)
- [How the ghost AI works](#how-the-ghost-ai-works)
- [Parameters](#parameters)
- [Reading the code](#reading-the-code)
- [Experiments to try](#experiments-to-try)
- [Differences from the original](#differences-from-the-original)
- [Troubleshooting](#troubleshooting)
- [Files](#files)
- [References](#references)

## Features

- **Single file**: everything lives in `index.html`. No build, no server.
- **AI visualization**: press `G` to draw each ghost's target tile and a line to it, including Inky's pivot point.
- **Original bug on demand**: press `B` to toggle the arcade's famous "facing up" offset bug for Pinky and Inky.
- **Arcade-style maze**: 28×31 tiles, warp tunnel, and a ghost house.
- **Mobile friendly**: swipe to steer.
- **High score**: saved in the browser's localStorage.

## How to play

### Online

Open [https://kumi0708.github.io/pacman-ghost-ai/](https://kumi0708.github.io/pacman-ghost-ai/) and press Enter / Space, or tap, to start.

### Locally

```bash
git clone https://github.com/kumi0708/pacman-ghost-ai.git
cd pacman-ghost-ai
open index.html   # macOS. On other systems, open index.html in your browser
```

No server is needed. Just open `index.html`.

### Controls

| Action | Input |
|---|---|
| Move | Arrow keys / WASD / swipe |
| Start / restart | Enter / Space / tap |
| Pause | P |
| Toggle target display | G |
| Toggle the original "facing up" bug | B |

The buttons below the maze toggle the same options.

## Game rules

- Eat every dot to clear the stage.
- Touching a ghost costs one life. You start with 3; when they run out, the game is over.
- Eating a power pellet turns the ghosts blue and makes them edible.
- An eaten ghost becomes a pair of eyes, returns to the ghost house, and revives.
- As stages advance, everything gets slightly faster and the blue time gets shorter.

### Scoring

| Item | Points |
|---|---|
| Dot | 10 |
| Power pellet | 50 |
| Blue ghost | 200 → 400 → 800 → 1600 (in the order eaten during one pellet) |

## How the ghost AI works

### Chase-mode targets

| Ghost | Color | Target tile | How it feels |
|---|---|---|---|
| Blinky | Red | Pac-Man's current tile | Chases straight at you |
| Pinky | Pink | 4 tiles ahead of Pac-Man's heading | Cuts you off |
| Inky | Cyan | Take the point 2 tiles ahead of Pac-Man, then double the vector from Blinky to that point | Looks like it teams up with Blinky for a pincer |
| Clyde | Orange | Pac-Man's tile if 8 or more tiles away; otherwise his own Scatter corner | Backs off when you get close |

Worked example (Pac-Man at `(7, 5)` facing right, Blinky at `(3, 5)`):

- Blinky's target is `(7, 5)`.
- Pinky's target is `(7, 5) + 4 × (1, 0) = (11, 5)`.
- For Inky, the pivot is `Q = (7, 5) + 2 × (1, 0) = (9, 5)`, so the target is `B + 2(Q − B) = (15, 5)`.

### Choosing a direction

There is no pathfinding (no A* or similar). Each time a ghost reaches a tile center, it compares its next options locally:

1. Discard walls and the direction it just came from (no U-turns). The only exception is the forced reversal when the mode changes.
2. For each remaining option, compute the **squared distance** from the neighboring tile to the target, and take the smallest.
3. On a tie, prefer Up → Left → Down → Right.

As in the arcade, a few intersections (two above the ghost house, and two on the same row as Pac-Man's start position) forbid turning up while a ghost is in a normal mode.

Because ghosts never look ahead at distant walls or dead ends, they seem clever but not perfect.

### Modes

| Mode | Behavior |
|---|---|
| **Scatter** | Each ghost heads for its home corner (Blinky: top right, Pinky: top left, Inky: bottom right, Clyde: bottom left) |
| **Chase** | Hunts Pac-Man using the rules above |
| **Frightened** | While a power pellet is active. Ghosts turn blue, pick random directions at junctions, and slow down. They flash for about the last 2 seconds |
| **Eyes** | After being eaten. Only the eyes remain and rush back to the ghost house |

Scatter and Chase alternate on a timer, which pauses during Frightened.

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Mode | Scatter | Chase | Scatter | Chase | Scatter | Chase | Scatter | Chase |
| Seconds | 7 | 20 | 7 | 20 | 5 | 20 | 5 | forever |

When the mode switches, every ghost outside the ghost house reverses direction. They also reverse when a power pellet is eaten.

## Parameters

Speeds are in tiles per second, taken straight from the code.

| Item | Value |
|---|---|
| Pac-Man speed | 7.6 (8.6 while ghosts are frightened) |
| Ghost base speed | 7.1 |
| Frightened ghosts / ghosts in the tunnel | base speed × 0.55 |
| Eyes (returning home) | 12 |
| Blinky speed-up (20 or fewer dots left / 10 or fewer) | × 1.06 / × 1.12 |
| Speed increase per stage | +2.5% (capped at stage 11) |
| Frightened duration | 6 s − 0.9 s × (stage − 1), minimum 0 |
| Lives | 3 |

Ghosts leave the house in the order Pinky → Inky → Clyde. Blinky starts outside.

| Ghost | Release condition |
|---|---|
| Pinky | Immediately |
| Inky | After 12 dots eaten in the current life |
| Clyde | After 30 dots eaten in the current life |
| Any | If no dot is eaten for 4 seconds, the next waiting ghost is released |

At stages where the Frightened duration reaches 0 (stage 8 and later), ghosts do not turn blue; they only reverse direction.

## Reading the code

Everything is inside the `<script>` of `index.html`, in this order:

| Section | Contents |
|---|---|
| Maze | `MAP` (array of strings), `canEnter`, `NO_UP_ZONES` |
| State | `newGame`, `buildLevel`, `resetActors`, `SCHEDULE` |
| Movement | `advance` (shared movement by tile + progress), `reverse` |
| Pac-Man | `pacCenter` (eat dots, choose direction), `updatePac` |
| Ghost AI | `chaseTarget` (the four targets), `ghostTarget`, `ghostCenter` (direction choice), `ghostSpeed`, `updateGhost` |
| Game flow | `startFright`, `releaseLogic`, `collisions`, `update` |
| Rendering | `drawMaze`, `drawDots`, `drawPac`, `drawGhost`, `drawDebug`, `render` |
| Input | Keyboard, buttons, swipe |

### How movement works

Every actor stores its position as the current tile `(tx, ty)`, a progress value `prog` (0–1) toward the next tile center, and a heading `(dx, dy)`. `advance` moves it by the given distance and calls a callback (`pacCenter` or `ghostCenter`) **only at the instant it reaches a tile center**. Since decisions only happen at tile centers, ghosts decide at intersections just like the arcade.

### How a ghost decides

`ghostCenter` lists the candidate directions in the order Up → Left → Down → Right, dropping walls, U-turns, and no-up intersections. It then keeps a candidate only if its squared distance is **strictly smaller** than the best so far, so on a tie the earlier direction in the list wins.

## Experiments to try

Small edits make the personalities easy to see:

- **Change Pinky's lookahead**: in `chaseTarget`, `case 1:`, change the `4` to `2` or `8`.
- **Change Clyde's retreat distance**: in `chaseTarget`, change `d2 >= 64` (8 tiles, squared).
- **Change Inky's multiplier**: in `chaseTarget`, `case 2:`, change the `2 *` on the target line to `1` or `3`.
- **Change the mode timing**: edit `SCHEDULE`. Setting it to `[0, Infinity]` means Chase forever.
- **Change the tie-break order**: reorder `PRIORITY`.
- **Change the maze**: edit `MAP`. `#` is a wall, `.` a dot, `o` a power pellet, `-` the ghost-house door, and a space is an empty path. Keep it 28 characters wide and 31 rows tall (a wrong size throws an error at startup).

## Differences from the original

This is a simplified version for learning.

- By default it does not reproduce the offset bug that affects Pinky and Inky when Pac-Man faces up. Press `B` to turn it on.
- Ghost release uses a simplified rule based on dot counts and an idle timer.
- Blinky's speed-up (Cruise Elroy) is simplified, and there are no bonus fruits.
- Speeds, Frightened durations, and the mode schedule are approximations, not the arcade's exact tables.
- There are no sound effects or music.
- The brief slowdown Pac-Man gets when eating a dot is not reproduced.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing moves | Press Enter / Space or tap to start. The game waits before the first start. |
| Keys do nothing | Click the page to give it focus. |
| The maze does not appear | Open the browser console and look for errors. If you edited `MAP`, make sure it is 28 wide and 31 tall. |
| Reset the high score | Delete the `pacHigh` entry from localStorage in your browser's developer tools. |

## Files

| File | Description |
|---|---|
| `index.html` | The game (HTML / CSS / JavaScript) |
| `README.md` / `README.en.md` | This document (Japanese / English) |
| `pacman_ghost_ai.md` | Notes on the ghost AI specification (Japanese) |
| `qiita_article.md` | Draft of the write-up article (Japanese) |
| `docs/screenshot.jpg` | Screenshot used in the README |

## References

- [The Pac-Man Dossier](https://www.gamedeveloper.com/design/the-pac-man-dossier) — ghost target calculations, direction priority, and mode details
- [Pac-Man (Wikipedia)](https://en.wikipedia.org/wiki/Pac-Man) — background on the game

*Pac-Man* is a trademark and copyrighted work of Bandai Namco Entertainment Inc. This project is an unofficial implementation for educational purposes.
