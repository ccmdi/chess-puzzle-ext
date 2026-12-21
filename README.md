# Chess Puzzle Extender

Finds the longest "only-move" line from a chess position.

Give it a FEN. On each White move, it asks Stockfish whether exactly one move is winning (+1.5 or better, with the second-best move below that). On Black's turn it tries the top 3 replies and keeps whichever line runs longest. White is always the side solving the puzzle.

## Build

You will need gcc, make and Stockfish. The engine is expected at `/usr/games/stockfish` (where `apt install stockfish` puts it), and it uses `fork`/`pipe`, so run it on Linux or WSL.

```bash
make
./cpe "<FEN>"
```

It prints the longest line it found, in UCI moves.
