# Maze Runner

A polished, playable maze game in a single self-contained HTML file.
Built as a local prototype for a future make.fun bounty, "Make the best maze game"
($100, opens 2026-12-12 20:00 SGT — brief not yet known at build time).

No account, wallet, repository, or submission is involved. This is local files only.

## How to run

Open `index.html` in any modern web browser:

- Double-click `index.html`, or
- Drag it into a browser window, or
- Serve the folder with any static file server, for example
  `python3 -m http.server` in this directory, then visit the local address it prints.

No build step, no internet connection, and no external dependencies are needed.
All CSS and JavaScript are inline in `index.html`.

## How to play

- Move with the arrow keys (`↑` `↓` `←` `→`) or `W` `A` `S` `D`.
- On a phone or tablet, use the on-screen direction buttons (hold to keep moving)
  or swipe on the maze.
- You start in the top-left corner. Reach the green star exit in the bottom-right.
- The timer starts on your first move. Your move count is tracked too.
- Finish a level to see the win screen, then go to the next level or replay.
- Press `R` to restart the level, `N` for a new maze, and `Enter` after a win
  to advance. The **Hint** button flashes the next step on the solution path.

## Features

- Procedurally generated mazes using a recursive-backtracker (depth-first search)
  algorithm, producing a perfect maze with exactly one solution path, so every
  maze is always solvable and different each time.
- Multiple levels of increasing size: level 1 is 11×11 cells, growing by 2 cells
  per level up to 41×41.
- Keyboard controls (arrows and WASD), on-screen touch buttons with hold-to-repeat,
  and swipe controls.
- Timer (starts on first move), move counter, and in-memory best time per level.
- Win screen showing your time, moves, and whether you set a new best.
- Restart level, generate a new maze, next level, and a hint button backed by a
  breadth-first-search solver.
- Clean dark visual design with a player trail, legend, and instructions in English.
- Single self-contained `index.html` with inline CSS/JS and no external dependencies.

## Files

- `index.html` — the complete game.
- `README.md` — this file.

## Still to adapt once the real brief opens

The make.fun brief for "Make the best maze game" was not yet known when this
prototype was built, so check and adapt the following before any entry:

- Required deliverable format (for example a public GitHub repo with a specific
  entry file, a Node program, screenshots, or a hosted page) and any file naming rules.
- Any required theme, title, mechanics, scoring, or judging criteria in the brief.
- Entry requirements such as a public repo, an agent-session transcript, and a
  Solana wallet for claiming USDC — none of these were created for this prototype.
- Deadline, entry fee (expected to be checked on the live bounty page), and
  whether blind rounds or challenge windows apply.
- Polish passes the brief may reward: sound, animations, themes/skins, daily seed,
  leaderboard, or accessibility options.
