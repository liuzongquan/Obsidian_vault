---
title: "Solution space path planning: A real-time human-centered path planning algorithm for en-route air traffic control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00064"
tags: ["SSPP", "空管路径规划", "冲突探测"]
---

# Solution space path planning: A real-time human-centered path planning algorithm for en-route air traffic control

提出面向航路管制的解空间路径规划算法SSPP，融合三类意图型冲突探测，在荷兰扇区2.5海里网格上平均3.20毫秒算出无冲突路径。

[阅读原文](https://arxiv.org/abs/2607.00064)

## 内容

arXiv:2607.00064v3 Announce Type: replace
Abstract: As technology advances, various algorithms have been proposed for air traffic management, yet their operational adoption in tactical control remains limited. This gap motivates a human-centered design emphasizing algorithmic interpretability, controller-relevant operational constraints, and real-time computation. Inspired by the interpretability and flexibility of solution space displays, as well as by the decision logic controllers naturally apply when enforcing operational constraints, this study extends the solution space concept to path planning and develops a fast conflict-free path-planning algorithm for en-route Air Traffic Control (ATC), termed Solution Space Path Planning (SSPP). The algorithm integrates three intent-based conflict detection methods---distance-based, time-interval-based, and zone-based---within the solution space framework to identify conflict-free paths in computationally efficient ways. SSPP is developed using both vertex-based and edge-based search nodes, resulting in two variants---SSPPV and SSPPE, respectively. Empirical results show that SSPPV paired with zone-based conflict detection achieves the lowest runtime, computing paths in 3.20 ms on average in a Dutch sector using a 2.5 nmi grid. SSPPV remains approximately 27.49 times faster than SSPPE on average across the conflict detection methods while offering competitive effectiveness, making it suitable for time-critical operations and uninterrupted 'what-if' probing in real time. An extension to SSPPV and SSPPE further examines the trade-off between delay minimization and separation requirements, demonstrating the flexibility of SSPP in revising optimization objectives. This study not only introduces a novel path-planning algorithm but also shows how such algorithms can be designed to align with human use and operational requirements, supporting their integration into future ATC systems.
