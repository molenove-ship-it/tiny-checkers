# tiny-checkers

An original 8x8 English-draughts (OpenSpiel dialect) engine in one file of
Python, at most 4,096 bytes. It plays the make.fun house ladder through the
env at `MAKEFUN_ENV_URL` (`POST /game`, `/move`), one game after another.

## Engine

- Negamax with alpha-beta, iterative deepening under a fixed node budget
  (never a clock), so two runs of a trial play identical moves.
- Transposition table, killer moves and a history table for ordering;
  capture-only quiescence so a leaf never has a forced capture to make.
- Evaluation: material (man 100, king 175) plus piece-square terms —
  advancement, back-rank guard and edge bonuses for men, centralisation
  for kings; material counts for more as pieces come off, so a lead is
  pressed home instead of drifting to a draw. Draw by the 40-ply
  no-capture rule is scored 0 in search.
- Node budget scales with the pieces left (20k opening, 44k middlegame, 25k endgame).
- Standard library only; no model calls, no randomness, no files read.

## Files

- `main.py` — the whole engine (a zlib-compressed payload; unpacks itself).
- `LICENSE` — MIT.
