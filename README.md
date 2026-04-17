# Reversi Game

This project is a single-file Reversi/Othello game built with HTML, CSS, and Vue.js. It is designed to run directly in a browser and includes the core Reversi rules plus a few extra gameplay features.

## Features

- Classic 8x8 Reversi board
- Legal move validation
- Automatic piece flipping in all 8 directions
- Score display for White and Black
- Turn switching and pass handling when a player has no valid move
- Victory and draw detection
- Valid move hints on the board
- Tip mode to highlight a recommended move
- Undo support
- Undo 2 moves for Player vs Computer mode
- Move history panel
- Flip animation for placed and captured pieces
- Player vs Computer mode with Easy, Medium, and Hard difficulty levels

## How to Play

1. White starts first.
2. Click a highlighted square to place a piece.
3. Any opponent pieces trapped between the new piece and another piece of your color are flipped.
4. If you have no valid moves, your turn passes automatically.
5. The game ends when neither player can make a legal move.

## Controls

- **Regret (Undo)**: Reverts the last move.
- **Undo 2 Moves**: Available in Player vs Computer mode to revert both the human and computer turns.
- **Play by Tip**: Highlights a suggested move.
- **Reset**: Restarts the game.
- **Difficulty**: Selects the AI strength when Player vs Computer is enabled.
- **Player vs Computer (Black)**: Enables computer-controlled Black moves.

## AI Difficulty

- **Easy**: Chooses from strong-looking moves with a bit of randomness.
- **Medium**: Uses a heuristic evaluation of board position, mobility, and flips.
- **Hard**: Uses minimax with alpha-beta pruning for deeper decision-making.

## Running the Game

Open [3. Reversi-game.html](3.%20Reversi-game.html) in a browser. The game loads directly from the HTML file and does not require a build step.

## Notes

- The game uses Vue.js from a CDN.
- Since this is a browser-based single file app, saving the HTML file is enough to keep changes.
- If you are playing against the computer, Black is controlled by the AI.