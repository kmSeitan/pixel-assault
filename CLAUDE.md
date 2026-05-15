# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the games

Open any `.html` file directly in a browser — no build step, no server, no dependencies. All games are self-contained single files.

```
start shooter.html        # Windows
open shooter.html         # macOS
```

## Git workflow

After every meaningful change: commit with a clean imperative message and push to `origin/main`. Keep unrelated changes in separate commits.

## Project structure

| File | Purpose |
|---|---|
| `shooter.html` | Pixel Assault — retro top-down shooter (main project) |
| `tictactoe.html` | Tic Tac Toe with minimax AI |

## shooter.html architecture

Single `<script>` block, ~720 lines. Sections in order:

1. **Constants** — `W=480`, `H=270` (logical canvas px), `SS=2` (sprite scale)
2. **Palette** — `P` object, integer keys → hex colour strings. Index `0` = transparent (skip draw).
3. **Sprite data** — `SP` registry populated via `def(key, w, h, flatArray)`. Player sprites are 8×12 (96 values); enemy sprites are 8×10 (80 values). Keys: `pd0`–`pd3` (player down frames), `pu`, `pl` variants; `ea`/`eb`/`ec` + frame number for walker/shooter/charger enemies; `ea_dead` etc. for death frames. Right-facing player is `pl` with `flipX=true`.
4. **SpriteRenderer** — `drawSprite(ctx, key, cx, cy, flipX)` iterates the flat pixel array, skips index 0, calls `fillRect` at `SS`×`SS` per pixel.
5. **Bitmap font** — `FONT` object, 5×7 bitmask glyphs. `drawText(ctx, str, x, y, colour, scale)` renders text. `tw(str, scale)` returns pixel width for centering.
6. **Input** — `input` singleton. `input.keys` is a `Set<KeyboardEvent.code>`. `input.mouse.justClicked` is set on `mousedown`, cleared by `input.flush()` which runs *after* `scene.update()` each frame.
7. **Entities** — `Player`, `Bullet`, `Particle`, `Enemy`. All use `(x, y)` as centre. `Enemy.type` is `'walker'`|`'shooter'`|`'charger'`. `Enemy.hit(dmg, parts)` returns `true` if the enemy was killed. `burst()` emits death particles.
8. **Collision** — `overlap(ax,ay,aw,ah, bx,by,bw,bh)` AABB check using half-sum distances. Player hitbox 12×14, enemy hitbox 12×12, bullet hitbox 3×3.
9. **SpawnSystem** — `reset(waves, mult)` loads a level's wave array. Advances wave index when `this.left===0` and no living enemies remain. Spawns from random canvas edges.
10. **Store** — thin `localStorage` wrapper, key `pxAssaultHi`.
11. **Level definitions** — `LEVELS[0..2]`. Each entry has `mult` (enemy speed multiplier), `ammo` (player starting ammo), and `waves[]` with `{count, types[], interval}`.
12. **Scene functions** — `goMenu()`, `goGame(levelIndex, carryScore)`, `goTransition(score, levelIndex)`, `goGameOver(score)`, `goVictory(score)` replace the global `scene` reference.
13. **Scene classes** — `MenuScene`, `GameScene`, `TransitionScene`, `GameOverScene`, `VictoryScene`. Each implements `update(dt)` and `draw()`.
14. **Main loop** — `requestAnimationFrame`, delta-time capped at 50 ms. Order per frame: `scene.update(dt)` → `scene.draw()` → `input.flush()`.

### Canvas coordinate system

The `<canvas>` element has `width="480" height="270"` (logical pixels) but is displayed at `960×540` via CSS — a clean 2× scale. `imageSmoothingEnabled = false` keeps pixels sharp. All game coordinates are in logical pixels.

### Adding a new level

Add an entry to `LEVELS` following the existing shape. `mult` scales all enemy base speeds; `ammo` sets the player's starting ammo for that level. `waves` is an array of `{count, types[], interval}` objects — `types` is an array of strings from which a random type is picked per spawn.

### Adding a new enemy type

1. Define sprite data with `def('xx0'...'xx3', 8, 10, [...])` and `def('xx_dead', 8, 10, [...])`.
2. Add constructor logic in `Enemy.constructor` keyed on `type`.
3. Add movement/behaviour in `Enemy.update`.
4. Map the prefix letter in `Enemy.draw` (`pre` variable).
5. Add the type string to any wave's `types` array.
