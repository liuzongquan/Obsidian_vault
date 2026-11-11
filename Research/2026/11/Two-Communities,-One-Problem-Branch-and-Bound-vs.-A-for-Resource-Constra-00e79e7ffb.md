---
title: "Two Communities, One Problem: Branch-and-Bound vs. A* for Resource-Constrained Project Scheduling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14426"
tags: ["A*", "分支定界", "RCPSP"]
---

# Two Communities, One Problem: Branch-and-Bound vs. A* for Resource-Constrained Project Scheduling

以RCPSP为基准比较B&B与A*，在480个实例上A*配合剪枝全部求得最优。

[阅读原文](https://arxiv.org/abs/2611.14426)

## 内容

arXiv:2611.14426v1 Announce Type: cross
Abstract: Branch-and-Bound (B&B) and $A^\*$ are popular exact search methods originating from Operations Research and Artificial Intelligence, respectively. Although the two methods share fundamental search principles, their different ways of exploring the search space can lead to substantially different computational performance. We investigate these differences using the Resource-Constrained Project Scheduling Problem (RCPSP) as an exemplary problem setting. We first establish the relationships between mixed-integer linear programming, state-action, and timed Petri-net representations. Since B&B and $A^\*$ admit numerous algorithmic enhancements, we focus on relatively basic implementations. This allows us to examine the fundamental differences between the methods rather than compare the performance of state-of-the-art solvers. By using the same lower bound and best-first node selection, we isolate the effects of the search mechanisms, particularly the identification of equivalent states reached through different scheduling decision sequences. Experiments on 480 benchmark RCPSP instances show that graph-based $A^\*$ substantially outperforms the B&B variants considered. With additional pruning rules, $A^\*$ proves optimality for all 480 instances, compared with 445 for best-first B&B under the same time and memory limits. Depth-first B&B uses less memory and can find feasible solutions even when the search does not finish within the time limit. Stronger linear programming relaxations reduce the search space but introduce considerable computational overhead. Our findings highlight the importance of duplicate-state detection and clarify the computational trade-offs between the search approaches. These insights can help researchers select an appropriate method and identify opportunities to incorporate effective mechanisms from one approach into the other.
