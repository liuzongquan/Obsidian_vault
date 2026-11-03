---
title: "Rubric-Guided Process Reward for Stepwise Model Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29310"
tags: ["RoRo", "过程奖励", "模型路由"]
---

# Rubric-Guided Process Reward for Stepwise Model Routing

提出RoRo评分标准引导的过程奖励框架，训练Rubricor与Judge评估中间路由决策，与结果奖励结合后优化逐步模型路由。

[阅读原文](https://arxiv.org/abs/2605.29310)

## 内容

arXiv:2605.29310v3 Announce Type: replace
Abstract: Stepwise model routing improves the efficiency of Large Reasoning Models (LRMs) by assigning each reasoning step to a suitable model. Recent methods formulate routing as a sequential decision process and train the router with reinforcement learning. However, although they model routing as a process, they still supervise the router with outcome rewards. Such rewards only reflect final answer correctness and fail to evaluate intermediate routing decisions, which can weaken performance and generalization. To address this gap, we propose RoRo, a rubric-guided process reward framework for stepwise model routing. RoRo first collects diverse routing trajectories and constructs preference pairs based on outcome, cost, and process quality. It then trains a Rubricor to generate a query-specific evaluation rubric and a Judge to score routing trajectories under this rubric through alternating optimization. The resulting process rewards are combined with outcome rewards to optimize the routing policy via GRPO. Experiments on five reasoning benchmarks under both same-family and cross-family settings show that RoRo consistently outperforms strong baselines and achieves better accuracy and cost trade-offs.
