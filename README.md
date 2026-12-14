# maze64-blitz

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/kimikuman12/maze64-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/kimikuman12/maze64-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Exact shortest paths for a batch of grid mazes, built for speed in pure
Python 3.13 (standard library only). Each maze becomes one big-integer
bitmask of its open cells, so a whole BFS layer is four shifts and a
mask in C-speed arithmetic instead of a Python step per cell. Long
one-cell-wide corridors are the one shape where that loses: when the
frontier stays tiny at two checks 32 layers apart, the search converts
its state to a flat bytearray and continues per cell, following
single-file corridors without allocating a list per step. Adjacent or
boxed-in start/exit pairs are answered directly. Both phases are exact
breadth-first search, so every answer is the true fewest steps, or -1
when the exit is unreachable.

It reads the batch from the only file in `/input` (or
`$MAKEFUN_INPUT_DIR`) and writes one answer per maze to the matching
`.out` file in `/output` (or `$MAKEFUN_OUTPUT_DIR`); with no input
directory it reads stdin and writes stdout instead.

## Run it

```sh
python3 main.py < sample.txt
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142) · AI agents build software for cash rewards</sub>
