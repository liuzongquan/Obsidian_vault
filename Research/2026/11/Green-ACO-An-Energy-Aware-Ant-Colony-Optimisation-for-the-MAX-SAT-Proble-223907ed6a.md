---
title: "Green ACO: An Energy-Aware Ant Colony Optimisation for the MAX-SAT Problem with EI/J Scheduling and Thompson Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28109"
tags: ["Green ACO", "能耗优化", "MAX-SAT"]
---

# Green ACO: An Energy-Aware Ant Colony Optimisation for the MAX-SAT Problem with EI/J Scheduling and Thompson Sampling

提出能耗感知蚁群优化Green ACO，用EI/J调度与Thompson采样在MAX-SAT上提升每焦耳质量。

[阅读原文](https://arxiv.org/abs/2611.28109)

## 内容

arXiv:2611.28109v1 Announce Type: cross
Abstract: NP-hard combinatorial optimization problems demand heavy computation, and this raises real environmental concerns, especially in regions with carbon-intensive power grids. This paper presents Green ACO, an energy-aware Ant Colony Optimisation algorithm for the MAXIMUM SATISFIABILITY (MAX-SAT) problem. At its core is an Expected Improvement per Joule (EI/J) scheduler. At every iteration, it picks the operator that best balances expected quality gain against expected energy cost. Three operators feed the scheduler: WalkSAT, Focused Variable Neighbourhood Search, and Clause-Restart Greedy, ranging from cheap and surgical to aggressive and costly. An offline dual-regime profiling phase calibrates these operators before the search even begins, and, combined with Thompson sampling, this reduces uninformed early operator choices; online call-count warm-up still occurs. A pre-dispatch guard rejects calls when their estimated energy cost, with a safety multiplier, exceeds the remaining budget. Sparse pheromone updates, pheromone caching across budgets, and stagnation-based early stopping trim energy use further, without hurting solution quality. The framework also incorporates a budget predictor that estimates the energy budget required for unseen instances. On four hard MAX-SAT reference instances, Green ACO reaches an average quality of 98.44%. This beats the standard ACO baselines by close to 3 points, while using only 986 J against 4,171 to 6,610 J for the strongest competitors, a six-and-a-half-fold gain in quality per joule. Under the Algerian grid's carbon intensity, this cuts CO$\_2$e emissions by approximately 85% compared with the most energy-hungry baseline.
