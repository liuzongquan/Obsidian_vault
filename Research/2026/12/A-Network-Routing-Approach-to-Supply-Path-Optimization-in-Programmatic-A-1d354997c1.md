---
title: "A Network Routing Approach to Supply Path Optimization in Programmatic Advertising"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11651"
tags: ["供给路径优化", "MILP", "程序化广告"]
---

# A Network Routing Approach to Supply Path Optimization in Programmatic Advertising

将程序化广告供给路径优化建模为DAG路由，MILP在820节点数据上可行性达96-98%。

[阅读原文](https://arxiv.org/abs/2611.11651)

## 内容

arXiv:2611.11651v2 Announce Type: replace
Abstract: Programmatic advertising relies on complex, multi-hop supply chains, creating an ``ad-tech tax'' that current Supply Path Optimization (SPO) heuristics struggle to resolve. We model this ecosystem as a Directed Acyclic Graph (DAG) using real-world OpenRTB data. To find the true network equilibrium, we introduce a two-speed architecture: an offline Mixed-Integer Linear Program (MILP) that approximates the logarithmic objective via SOS2 to establish a theoretical benchmark for Nash Social Welfare (NSW), alongside a fast K-Shortest Paths (KSP) heuristic for real-time execution. Testing on a programmatic DAG with 820 nodes and 2,854 arcs across a 50-publisher cohort reveals major flaws in existing methods. First, standard decentralized routing fails 74\%--76\% of the time due to cascaded fees and latency timeouts, halving typical welfare even when transactions clear. Second, simply minimizing hops (Shortest Path) is also inefficient: by ignoring buyer budgets, it caps transaction feasibility at 92\%. In contrast, our MILP approach optimizes clearing prices to reach 96\%--98\% feasibility with significantly higher NSW ($p < 10^{-13}$), proving that optimal paths require no more than 4 hops. Finally, sensitivity analysis confirms 100.0\% structural stability against reserve-price fluctuations; the optimal network absorbs financial shocks seamlessly through margin compression rather than path fragmentation.
