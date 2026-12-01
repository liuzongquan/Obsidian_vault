---
title: "ERD-MACO: Exact Reload Decoding in Matrix-Based Ant Colony Optimization for Hierarchical Replenishment Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15338"
tags: ["蚁群优化", "补货路径", "精确解码"]
---

# ERD-MACO: Exact Reload Decoding in Matrix-Based Ant Colony Optimization for Hierarchical Replenishment Routing

提出ERD-MACO，用精确补货解码器优化分层补货路径，百城算例平均路径缩短6.87%。

[阅读原文](https://arxiv.org/abs/2611.15338)

## 内容

arXiv:2611.15338v2 Announce Type: replace-cross
Abstract: In hierarchical replenishment routing, a vehicle of limited capacity delivers to every city once and reloads at cities that it has already served. Existing search methods optimize the delivery order alone and fix reloads by a greedy rule. This paper proposes ERD-MACO, exact reload decoding in matrix-based ant colony optimization, in which an exact reload decoder computes, within a label budget, the optimal reload plan of each delivery order. ERD-MACO has three components. The exact reload decoder is a labeling algorithm; dominance between labels, a distance bound and a relaxation of the stop limits keep it exact and light enough for every order. The colony construction builds the orders of a whole colony with array operations. The batch local search screens 2-opt and relocation moves by distance and decodes the selected candidates in one batch. Together, the components score orders by the best route that they admit, so short reloads made in advance replace long return trips. On a 100-city benchmark built from Korean data, ERD-MACO reaches a mean route length of 2869.9 km, against 3081.7 km for the same search with greedy decoding, a significant reduction of 6.87%. At equal running time, where the greedy search performs a thousand times as many evaluations, ERD-MACO is still significantly shorter, by 3.39%. Exact decoding also shortens the routes of a genetic algorithm and of a MAX-MIN ant system, by 6.40% and 9.34%, and the tighter the supply, the larger the gain.
