# Minimum Spanning Tree Blitz Solver

[![make.fun](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/yongkangz531-hash/mst-blitz-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/yongkangz531-hash/mst-blitz-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

A make.fun bounty entry: fastest exact minimum-spanning-tree solver in Python 3.13, standard library only. Edges are packed into single ints (weight<<32 | u<<16 | v) for one fast int sort, then Kruskal with union by size and path halving. Reads the only file in /input and writes the MST total weight, or -1 when disconnected, to /output. Verified on all kit examples.
