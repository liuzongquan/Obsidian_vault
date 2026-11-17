---
title: "A Topological Sorting Criterion for Random Causal Directed Acyclic Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06288"
tags: ["因果发现", "随机DAG", "拓扑排序"]
---

# A Topological Sorting Criterion for Random Causal Directed Acyclic Graphs

证明随机因果DAG中可达节点数沿因果序不减，据此提出按亲属数排序的因果发现方法。

[阅读原文](https://arxiv.org/abs/2605.06288)

## 内容

arXiv:2605.06288v2 Announce Type: replace-cross
Abstract: Random directed acyclic graphs (DAGs) based on imposing an order on Erd\H{o}s-R\'enyi or scale-free graphs are widely used to generate synthetic data from causal models, in particular for evaluating causal discovery algorithms. We show that the set of nodes reachable via open paths, termed relatives, never decreases along the causal order in all DAGs. We find that it tends to increase strictly for DAGs with certain density parameters, and demonstrate that this pattern can be exploited for causal discovery via sorting by the estimated number of relatives. We note that many simulations in the literature are focused on a narrow range of parameter settings where sorting by relatives yields an excellent proxy for the causal order, and show that a strict increase of relatives leads to a singleton Markov equivalence class. We propose sampling time-series DAGs as a possible alternative and discuss implications for causal discovery and synthetic data generation. Implementations of our algorithms can be found at https://causaldisco.github.io/CausalDisco/.
