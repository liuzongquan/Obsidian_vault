---
title: "REAP: Learning General Rearrangement Heuristics from Motion-Planner Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23973"
tags: ["REAP", "重排任务", "运动规划器"]
---

# REAP: Learning General Rearrangement Heuristics from Motion-Planner Feedback

提出REAP框架，以运动规划器为监督学习关系图网络启发式，动作排序首选94%几何可行且规划器查询少一个量级。

[阅读原文](https://arxiv.org/abs/2610.23973)

## 内容

arXiv:2610.23973v1 Announce Type: cross
Abstract: Robotic rearrangement tasks require planning sequences of actions that fulfill high-level specifications while also being geometrically feasible. Symbolic abstractions make the combinatorial structure of rearrangement tasks tractable, but they usually do not fully capture the geometric constraints that determine which actions a robot can actually realize. These constraints are hard to express in the symbolic model. We propose REAP (Rearrangement with Elicited Action Preconditions), a framework in which a relational graph neural network heuristic is learned over a simple symbolic abstraction. A motion planner serves as a supervisor that elicits the hidden geometric preconditions of the problem during training. Deployed with greedy best-first search, the learned heuristic generalizes out-of-distribution along object count, plan length, and object arrangement, and can be trained jointly on several domains. Compared to classical heuristic search and learning-based baselines, REAP solves more problems, requires roughly an order of magnitude fewer motion-planner queries than comparable methods, and the action it ranks first is geometrically feasible in 94% of sampled states, against 22% for a random choice.
