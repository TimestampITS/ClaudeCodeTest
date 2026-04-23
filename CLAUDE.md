# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A self-contained Tic-Tac-Toe game in a single HTML file (`tictactoe.html`). No build tools, no dependencies, no package manager — open the file directly in a browser to run it.

## Architecture

Everything lives in `tictactoe.html`:

- **CSS** (inline `<style>`) — dark-themed layout with a grid board, score boxes, and mode buttons.
- **HTML** — static structure: title, mode selector, status line, 9-cell board, scoreboard, reset button.
- **JavaScript** (inline `<script>`) — all game logic:
  - `init()` / `resetGame()` — board state initialisation.
  - `play(i)` — handles a move at cell index `i` (0–8).
  - `checkResult()` — checks win/draw after each move, updates scores.
  - `cpuMove()` / `bestMove()` — simple CPU: win > block > prefer center/corners/edges.
  - `render()` — syncs DOM cells to the `board` array.
  - `setMode('pvp'|'cpu')` — switches between two-player and CPU modes.

State is held in module-level variables: `board` (9-element array), `current` ('X'|'O'), `gameOver`, `mode`, `scores`.

## Git workflow

Every meaningful change should be committed with a clean message and pushed to GitHub (`origin/master`):

```bash
git add <file>
git commit -m "Short imperative description"
git push
```
