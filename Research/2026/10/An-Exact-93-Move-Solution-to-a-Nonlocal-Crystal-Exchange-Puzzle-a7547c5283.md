---
title: "An Exact 93-Move Solution to a Nonlocal Crystal-Exchange Puzzle"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29493"
tags: ["水晶交换谜题", "精确求解", "广度优先搜索"]
---

# An Exact 93-Move Solution to a Nonlocal Crystal-Exchange Puzzle

给出11x11水晶交换谜题的93步最优解，并用代价受限广度优先搜索排除更短解。

[阅读原文](https://arxiv.org/abs/2610.29493)

## 内容

arXiv:2610.29493v1 Announce Type: new
Abstract: We determine the minimum number of directional commands needed to solve alevel of Order of the Sinking Star, modeled as a crystal-exchangepuzzle on an 11\*11 board. A command swapsthe player with the nearest crystal in the selected row or column, regardlessof distance; only an empty ray permits an ordinary unit walk. Two gates admitthe player to the exit exactly while all sixteen crystals occupy their targetcells. We give an explicit 93-command solution and exclude every shortersolution by an exact, cost-bounded breadth-first search. The search representsa position by its seventeen occupied cells and one active cell. Its admissibleheuristic partitions command costs between a compressed core abstraction andresidual motion, strengthened by a necessary activation detour and a cornervisit condition. The completed computation retained 605,349,215 occupied setsand 1,863,925,136 states. We prove the reductions and pruning conditions,describe the exact storage scheme, and provide source code, execution logs,and a reproduction driver. The result is a computer-assisted proof for thespecified instance, with an explicit implementation trust boundary.
