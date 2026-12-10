# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla + HTML5 Canvas. No hay `package.json`, build, linter ni tests: son solo tres archivos estáticos (`index.html`, `style.css`, `game.js`). Para probar, abrir `index.html` en el navegador o servir la carpeta (`python -m http.server 8000`). El README (en español) documenta controles y mecánicas.

## Arquitectura (`game.js`)

Todo el estado vive en variables globales de módulo (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, ...) declaradas con un único `let` y asignadas en `init()`. Notas que requieren leer varias partes:

- **Tablero**: matriz `ROWS × COLS`; `0` = vacío, `1–7` = índice en `COLORS`/`PIECES` (el índice 0 es `null` en ambos arrays; el tipo de pieza coincide con el valor de sus celdas).
- **Flujo de bloqueo**: `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. Lo llaman tanto `loop` (gravedad), como `softDrop` y `hardDrop`. `spawn()` dispara `endGame()` si la pieza nueva ya colisiona.
- **Game loop**: `loop(ts)` acumula `dropAccum` y baja una fila al superar `dropInterval`. El id de `requestAnimationFrame` se guarda en `animId`; `init()`, `endGame()` y `togglePause()` lo cancelan, y reanudar la pausa reinicia `lastTime` para evitar un salto de `dt`.
- **Colisión**: `collide(shape, ox, oy)` permite `ny < 0` (sobre el tablero) y valida contra paredes/suelo/`board`. La rotación (`tryRotate`) usa wall kicks simples `[0,-1,1,-2,2]` sobre `rotateCW`.
- **Puntuación/velocidad**: `LINE_SCORES[cleared] * level`; nivel = `floor(lines/10)+1`; `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop +1 por fila, hard drop +2 por celda.
- **Renderizado**: `draw()` repinta todo cada frame (grid, tablero, ghost con alpha 0.2, pieza actual); `drawNext()` solo se llama desde `spawn()`. `drawBlock` es compartido por ambos canvas.

## Acoplamientos a tener en cuenta

- `game.js` obtiene elementos por id (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`); renombrarlos en `index.html` rompe el juego.
- Las dimensiones del `<canvas id="board">` (`300×600`) están fijas en `index.html` y deben ser `COLS*BLOCK × ROWS*BLOCK`; si se cambian `COLS`/`ROWS`/`BLOCK` hay que actualizarlas a mano.
- El panel de controles en `index.html` es texto estático; actualízalo si cambias las teclas del `keydown` listener (que además acepta `X` para rotar).
