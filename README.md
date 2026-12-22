# Local Chess Game

A two-player chess game built with JavaScript and jQuery. Both players share one browser and take turns on the same board. Express serves the files locally. The game rules run in the browser.

![Local chess board and pieces](view.png)

## Play locally

Install Node.js and npm, then run these commands from the repository root.

```sh
npm install
node server.js
```

Open [localhost:8000](http://localhost:8000). The page loads jQuery from a CDN, so the browser needs an internet connection. Select a piece, then select its destination. White moves first.

The game includes castling, en passant, pawn promotion, checkmate and stalemate detection. It is a local prototype with no computer opponent or online matchmaking.

## How the game checks a move

A rook can normally move sideways. But what if it is the only piece standing between its king and an opposing rook? Moving it sideways would expose the king.

The game handles this in three steps.

1. Each [piece](public/js/pieces) generates candidate moves based on its movement rules and the pieces around it.
2. The [rules](public/js/Rules.js) try candidate moves on a [copy of the board](public/js/Board.js) and filter out moves that would leave the player's king in check.
3. The [game controller](public/js/Game.js) handles the player's selection, applies the move and checks the resulting position.

## Try a short game

To check the game's response to a quick checkmate, start a new game and take both sides.

| Turn | White | Black |
| --- | --- | --- |
| 1 | Pawn from f2 to f3 | Pawn from e7 to e5 |
| 2 | Pawn from g2 to g4 | Queen from d8 to h4 |

This position is known as Fool's Mate. Black's queen gives check along the diagonal to e1. White has no legal reply.

## Testing priorities

The next step is to add automated tests for positions where a move looks legal but exposes the king, castling through check, and the difference between checkmate and stalemate.
