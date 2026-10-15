---
title: "Decomposability-Guided Cooperative Coevolution for Large-Scale Itinerary Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.06121"
tags: ["协同进化", "行程规划", "多目标优化"]
---

# Decomposability-Guided Cooperative Coevolution for Large-Scale Itinerary Planning

分析大规模行程规划的可分解性并给出弱可分解充分条件，提出多目标协同进化算法，在34个测试算例上平均超体积最高。

[阅读原文](https://arxiv.org/abs/2506.06121)

## 内容

arXiv:2506.06121v3 Announce Type: replace
Abstract: Large-scale itinerary planning is a variant of the traveling salesman problem, aiming to determine an optimal path that maximizes the collected point-of-interest (POI) scores while minimizing travel time and cost, subject to travel duration constraints. This paper analyzes inter-component dependence in large-scale itinerary planning and establishes sufficient conditions for weak decomposability, under which an optimal path can visit each cluster as a contiguous subpath. Guided by this weak decomposability, we propose a novel multi-objective cooperative coevolutionary algorithm for large-scale itinerary planning, addressing the challenges of component imbalance and interactions. Specifically, we design a dynamic decomposition strategy based on the normalized fitness within each component, define optimization potential considering component scale and contribution, and develop a computational resource allocation strategy. Finally, we evaluate the proposed algorithm on 18 real-world test cases, eight large-scale semi-synthetic test cases, and eight adapted public clustered orienteering problem benchmark cases. Comparative results show that the proposed algorithm achieves the highest mean hypervolume across all 34 test cases and significantly outperforms the compared algorithms. Ablation and optimizer-decoupling analyses further validate the effectiveness of its core mechanisms and the general applicability of the proposed framework, with particularly pronounced performance gains on large-scale benchmark instances.
