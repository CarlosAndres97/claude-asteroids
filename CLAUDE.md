# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no build step, bundler, linter, or test suite. Nothing is installed.

- Run: open `index.html` directly in a browser, or serve the folder with `npx serve .` and visit `http://localhost:3000` (per README).
- Verification is manual: play the game in a browser and check the behavior you changed. Do not invent test or lint commands.

## Architecture

The whole game is two files, with no modules and no globals beyond the top-level `let`/`const`/`function` declarations in classic scripts.

- `index.html` holds the page, inline CSS, and a fixed `<canvas id="canvas" width="800" height="600">`. It loads `game.js` as a classic script at the end of `<body>`.
- `game.js` (`'use strict'`) contains everything else. `W = 800` and `H = 600` are duplicated as constants there, so keep them in sync with the canvas attributes in `index.html`.

`game.js` is organized in this order, and later sections depend on earlier ones:

1. **Input.** `keydown`/`keyup` update `keys[code]`. `justPressed[code]` is set only on the transition from released to held, so key auto-repeat does not retrigger it. `pressed(code)` returns that flag and clears it, so it is an edge-trigger that is consumed on read. Shooting uses `pressed('Space')`.
2. **Entities.** `Bullet`, `Asteroid`, `Ship`, and `Particle` each have `update(dt)` and `draw()`. Entities that are finished set `dead = true`, and the main loop filters them out of their arrays. Motion wraps around the edges (`wrap`), so space is a torus.
3. **Global game state.** `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, and `state`, where `state` is `'playing' | 'dead' | 'gameover'`.
4. **`update(dt)` and `draw()`.** `update` is a state machine that branches on `state`. `draw` is a single full-canvas repaint each frame.
5. **Loop.** `requestAnimationFrame(loop)` calls `update` and then `draw`. `dt` is clamped to 0.05 s. There is no fixed timestep.

### Game flow (state machine in `update`)

- `playing`: ship, bullets, asteroids, and particles update. Bullets are checked against asteroids (circle distance vs. `radius`). Each hit awards `POINTS[size]`, spawns particles, and calls `split()`, which yields two asteroids one size smaller. Size 1 does not split. Then the ship is checked against asteroids, using `radius + a.radius * 0.82`, but only when `ship.invincible <= 0`.
- A ship hit calls `killShip()`. If lives remain, `state` becomes `'dead'` for a 2 s `deadTimer`. Asteroids keep moving during this time, and the ship resets when the timer ends. When lives reach 0, `state` becomes `'gameover'`, and Space calls `initGame()`.
- When `asteroids.length === 0`, `nextLevel()` runs. It increments `level`, clears bullets and particles, resets the ship, and spawns `3 + level` large asteroids. Score carries over.
- Spawning uses `SAFE_DIST = 130` from the center, so asteroids do not appear on top of the ship.

### Size tables

`Asteroid` size is 1 (small), 2 (medium), or 3 (large). `RADII`, `SPEEDS`, and `POINTS` are indexed by size, and index 0 is unused padding. Keep all three arrays aligned when you change them.

## Gotchas

- `README.md` describes power-ups and a shooting star. Those were removed (commit `13e713f`), so the README is out of date. Follow the code, not the README, on those features.
- `pressed()` flags persist until read. The `dead` state does not call `pressed('Space')`, so a Space press during the death pause can still be pending when play resumes. Keep that in mind when adding input handling.
- UI strings and comments are in Spanish (`NIVEL`, `PUNTAJE`, `ESPACIO PARA REINICIAR`). Keep new player-facing text consistent with that.
