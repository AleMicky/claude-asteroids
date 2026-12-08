# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas + vanilla JS (ES6+). No dependencies, no bundler, no build step, no tests, no linter. The README and in-game text are in Spanish; keep new user-facing strings and comments in Spanish for consistency.

## Running

Open `index.html` directly in a browser, or serve locally with `npx serve .` (http://localhost:3000). Reload the page to see changes.

## Architecture

All logic lives in a single script, `game.js` (loaded by `index.html`, which provides the `#canvas` element). It is a classic fixed-structure game loop:

- `loop(ts)` → `update(dt)` → `draw()` via `requestAnimationFrame`. `dt` is in seconds and clamped to 0.05 to avoid big jumps after tab switches. All speeds/accelerations are expressed per second.
- Global mutable state (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`, `deadTimer`) is reset by `initGame()`. `state` is a small state machine: `'playing'` → `'dead'` (2s respawn timer, asteroids keep moving) → `'playing'`, or → `'gameover'` (Space restarts).
- Entity classes (`Ship`, `Bullet`, `Asteroid`, `Particle`) each own `update(dt)` and `draw()`. Entities are removed lazily: set `dead = true`, then the arrays are re-filtered in `update`.
- The world is toroidal: positions wrap with `wrap(v, max)` against the fixed logical size `W × H` (800×600). Particles are the exception and do not wrap.
- Input: `keys` holds held state; `justPressed` + `pressed(code)` gives a one-shot edge-triggered read (used for Space so firing is one bullet per press, with a 0.2s cooldown in `Ship.tryShoot`).
- Asteroid size is an index (1 small, 2 medium, 3 large) into the parallel tables `RADII`, `SPEEDS`, `POINTS`; `split()` spawns two of `size - 1`. Note `POINTS` gives small asteroids the most points.
- Collisions are circle-based (`dist` vs radii). Ship-vs-asteroid uses `a.radius * 0.82` as a forgiving hitbox and is skipped while `ship.invincible > 0` (also drives the respawn blink in `Ship.draw`).
- Clearing all asteroids calls `nextLevel()`, which resets the ship and spawns `3 + level` large asteroids outside a safe radius around the center.

Rendering is vector-style (white strokes on black), with no image assets.

## Notes

Power-ups and the "shooting star" asteroid were removed from the code (see git history), but the README still mentions them.
