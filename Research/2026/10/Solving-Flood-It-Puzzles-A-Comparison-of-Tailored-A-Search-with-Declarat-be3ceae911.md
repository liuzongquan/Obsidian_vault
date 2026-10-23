---
title: "Solving Flood-It Puzzles: A Comparison of Tailored A* Search with Declarative Solver Approaches"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31100"
tags: ["Flood-It", "A*搜索", "SAT求解"]
---

# Solving Flood-It Puzzles: A Comparison of Tailored A* Search with Declarative Solver Approaches

对比A*搜索与SAT、整数规划、约束规划求解Flood-It谜题，A*在约75%实例中找最短解最快。

[阅读原文](https://arxiv.org/abs/2610.31100)

## 内容

arXiv:2610.31100v1 Announce Type: new
Abstract: We present an optimized approach for finding minimal move sequences to solve Flood-It puzzles using A\* search and compare it with approaches using SAT, Integer Programming, and Constraint Programming solvers. The performance of A\* search is considerably improved by using an appropriate heuristic and sophisticated equivalences of game states to limit the search space. Each aspect is systematically evaluated, providing insights that generalize to other problems. By comparing the best variant of each approach, the A\* search is the fastest in finding a minimal solution in about 75 % of the Flood-It instances tested. This result is in line with our expectation since A\* specifically looks for a minimum solution. In contrast, the SAT-based approach is designed to solve the decision problem of whether a solution with a given length exists. An iterative search is required to determine a minimum solution length using a SAT-based approach. However, with increasing complexity, quantified by the minimum solution length, the SAT-based approach outperforms A\*. We also compared the different approaches to the decision problem, where A\* again performed best for the largest number of puzzles. Here, again, SAT supersedes A\* for higher complexities, albeit with a lower crossing point.
