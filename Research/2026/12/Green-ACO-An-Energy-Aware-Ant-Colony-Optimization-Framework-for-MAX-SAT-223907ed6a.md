---
title: "Green ACO: An Energy-Aware Ant Colony Optimization Framework for MAX-SAT"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28109"
tags: ["Green ACO", "MAX-SAT", "能耗调度"]
---

# Green ACO: An Energy-Aware Ant Colony Optimization Framework for MAX-SAT

提出能耗感知的Green ACO，以每焦耳期望改进调度算子，MAX-SAT解质量98.44%且每焦耳质量提升6.5倍。

[阅读原文](https://arxiv.org/abs/2611.28109)

## 内容

arXiv:2611.28109v2 Announce Type: replace-cross
Abstract: NP-hard combinatorial optimization problems require substantial computational resources, raising significant environmental concerns, particularly in regions with carbon-intensive electricity grids. This paper presents Green ACO, an energy-aware Ant Colony Optimization framework for the Maximum Satisfiability (MAX-SAT) problem. At its core is an Expected Improvement per Joule (EI/J) scheduler, which selects, at each iteration, the operator that best balances expected solution quality improvement against energy consumption. Three operators feed the scheduler: WalkSAT, Focused Variable Neighbourhood Search, and Clause-Restart Greedy, ranging from inexpensive and targeted to more aggressive and computationally costly. An offline dual-regime profiling phase calibrates these operators before the search begins. Combined with Thompson sampling, this reduces uninformed early operator selections, although online call-count warm-up is still required. A pre-dispatch guard rejects calls when their estimated energy cost, adjusted by a safety multiplier, exceeds the remaining budget. Sparse pheromone updates, pheromone caching across budgets, and stagnation-based early stopping further reduce energy consumption without compromising solution quality. The framework also incorporates a budget predictor to estimate the energy requirements of unseen instances. On four challenging MAX-SAT reference instances, Green ACO achieves an average solution quality of 98.44%. This outperforms standard ACO baselines by nearly three percentage points while consuming only 986 J, compared with 4,171-6,610 J for the strongest competitors, yielding a 6.5-fold improvement in quality per joule. Under the Algerian electricity grid's carbon intensity, this corresponds to an approximately 85% reduction in CO2e emissions compared with the most energy-intensive baseline.
