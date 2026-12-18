# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no build, package manager, linter, or test suite. The game is plain HTML/CSS/JS with no dependencies.

- Run: open `index.html` directly, or serve the folder (e.g. `python3 -m http.server 8000`, then visit `http://localhost:8000`). Serving over HTTP is the recommended path, per the README.
- Test: none exists. Verify changes by playing in the browser; there is no automated way to run a single test.
- Syntax check (optional): `node --check game.js` (the file is a classic script, not a module).

## Architecture

Three files, loaded as plain scripts (`index.html` → `<script src="game.js">`), no modules:

- `index.html` defines the two canvases (`#board` 300×600 for the playfield, `#next-canvas` for the preview), the HUD elements (`#score`, `#lines`, `#level`), and the `#overlay` used for PAUSA and GAME OVER. `game.js` looks these up by id at load time, so renaming any id breaks the game silently at runtime.
- `style.css` is purely presentational (dark arcade theme, overlay styling). It has no logic.
- `game.js` holds all state and logic as top-level globals (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropAccum`, `dropInterval`, `animId`).

Key design points in `game.js`:

- **Board model**: `board` is a `ROWS × COLS` (20×10) array of ints; `0` is empty, `1–7` is the piece type/color index into `COLORS` and `PIECES`. The piece's `shape` is a square matrix of the same ints, so color comes from the shape cell value.
- **Piece state**: `current` is `{ type, shape, x, y }`. Rotation replaces `shape`; there is no precomputed rotation table, `rotateCW` computes it on the fly.
- **Collision is the single source of truth**: `collide(shape, ox, oy)` is used for movement, rotation (`tryRotate` with kicks `[0, -1, 1, -2, 2]`), drop, ghost projection (`ghostY`), and spawn-time game-over detection.
- **Locking flow**: any path that ends a piece (`hardDrop`, `softDrop` when blocked, or the timed step in `loop`) calls `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next` to `current`, and calls `endGame()` if the new piece collides immediately.
- **Timing**: `loop(ts)` is a `requestAnimationFrame` loop that accumulates `dt` into `dropAccum` and steps the piece when it reaches `dropInterval`. Rendering (`draw()`) runs every frame, so gravity and drawing share one loop. Pause cancels the frame; resume calls `loop` directly.
- **Scoring and levels**: line clears score `LINE_SCORES[n] × level`, hard drop +2 per row, soft drop +1 per row. `level = floor(lines / 10) + 1`, and `dropInterval = max(100, 1000 − (level−1)·90)`. `updateHUD()` must be called after any state change that should show up in the DOM.
- **Input**: one `keydown` listener on `document` handles all controls, with `KeyP` handled before the paused/game-over guard so pause still works. Key codes are `e.code` (layout-independent), not `e.key`.
- **Lifecycle**: `init()` resets all state and starts the loop; it is run on load and by the restart button. It also cancels any previous `animId` first.

## Gotchas

- Game text is in Spanish (overlay labels "PAUSA", "GAME OVER", "Puntuación"); keep UI strings consistent with the existing language.
- `loop()` reschedules itself after `lockPiece()` even when that call ended the game, so the loop can keep running after `endGame()` cancelled the first frame. Keep this in mind when changing game-over or loop control flow.
