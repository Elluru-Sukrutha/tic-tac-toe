# Tic Tac Toe (Human vs Computer)

A single-file browser **Tic Tac Toe** game built with HTML, CSS, and vanilla JavaScript. Play as **X** against the computer (**O**) across three difficulty modes with persistent scores and synthesized Web Audio sound effects.

## Features

- **Three Difficulty Levels:**
  - **Easy:** Computer picks random available squares.
  - **Medium:** Mixes optimal moves and random moves (~50/50).
  - **Hard:** Uses a depth-weighted **Minimax** algorithm to play optimally and pick randomly among tied best moves.
- **Persistent Scoreboard:** Tracks wins, draws, and computer wins in `localStorage` (`ticTacToeScores_v1`), with a **Reset Scores** button when you want a fresh start.
- **Web Audio Sound Effects:** Synthesizes subtle tones for player moves, computer moves, wins, losses, and draws with zero external audio files, plus a mute toggle persisted in `localStorage` (`ticTacToeSoundEnabled_v1`).
- **Responsive UI & Animations:** Styled card layout with turn indicators, status banners, piece pop-in animations, and winning-line highlights.

## Project Structure

```text
.
├── index.html   # Complete HTML, CSS, and JavaScript game implementation
└── README.md