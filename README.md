[![tiny-checkers-01](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/champeil/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/champeil/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers 4KB

![Tiny Checkers 4KB](docs/intro.png)

A checkers engine in at most 4,096 bytes of Python. `main.py` is the whole
entry: an LZMA payload and its unpacker, 3,766 bytes. Standard library only,
no file read, no model calls.

## Engine

- **Board.** Four bitboards over the 32 dark squares, `sq = rank*4 + file//2`,
  a1 = 0, with per-square jump and step lists precomputed.
- **Moves.** Compulsory captures, chains by the same piece, crowning ends the
  move; men forward only, kings all directions, no flying kings. Perft against
  an independent generator: d5 7361, d6 36768, d7 179740.
- **Search.** PVS with a Zobrist transposition table, killer and history
  ordering, capture quiescence, aspiration windows. A fixed 16000-node budget:
  no clock is read, so a trial replays byte for byte.
- **Eval.** Tapered by piece count: material, men by rank, king centrality,
  edge men, back row and tempo, each with middlegame and endgame values.

## Practice trials

Seven trials, `grade-local --instances 7`, all `valid: true`, every replay
matching its live pass:

    1104  1022  1138  1080  1091  1092  1052      mean 1083

Every game ended by `no_moves`, about half the clock used. This beats depth-4,
trades with depth-6, takes games off depth-8. The gap to the 1,330 bar is
evaluation, not speed: doubling search speed to reach depth 8 moved the mean
not at all.

## A tuning mistake worth recording

The first weights were fitted by ridge regression onto `root()` scores. That is
circular, and it showed: a king (88) worth less than a man (95) in the
endgame, and negative rank bonuses paying a man to stay home. Refitting on
game outcomes made the same point from the other side: the rank terms are
collinear with material, so only their differences are identifiable, and our
own games are too weak a signal to teach good checkers. The shipped vector
comes from fundamentals instead (a king is a man that also moves backwards,
men gain as they advance, central kings beat rim ones) and beat the tuned one
58% over 40 games on random openings.

Measurement was unreliable too: the first arena played from the standard start
only, so every "24-game" match was two deterministic games.

## Checks

    perft d1-d7 vs independent generator     exact
    60 random games, move lists              0 mismatches
    ab() vs plain minimax, 150 positions     0 mismatches
    eval features vs eval, 300 positions     0 mismatches
    mirror symmetry (swap + zero tempo)      0 mismatches

## What is not here

No 3-piece tablebase: 317,440 raw triples will not fit in the ~700 spare bytes,
and the draws that cost this engine points ended at 4 to 12 pieces with no
capture in 40 plies, so a 3-piece table could not convert one of them.

MIT, per `LICENSE`.
