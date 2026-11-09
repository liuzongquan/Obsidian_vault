---
title: "Travel Cost Calibration for Multi-Agent Target Assignment and Pathfinding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09396"
tags: ["TAPF", "多智能体路径规划", "代价校准"]
---

# Travel Cost Calibration for Multi-Agent Target Assignment and Pathfinding

论文提出用快速次优 MAPF 反馈校准旅行代价估计的迭代目标分配与路径规划方法，较大实例上解质量优于现有规划器。

[阅读原文](https://arxiv.org/abs/2611.09396)

## 内容

arXiv:2611.09396v1 Announce Type: new
Abstract: Target assignment and pathfinding (TAPF) is an appealing extension of classical multi-agent pathfinding (MAPF): each agent has a set of targets, and the planner must both assign a target to each agent and plan collision-free paths for them. A trivial approach is to compute an assignment that minimizes the total single-agent shortest-path distance over agent--target pairs, and then solve the resulting MAPF instance. However, this approach falls short because the shortest-path distance remains a proxy that ignores interference among agents. Assigning targets based on the costs agents actually pay, which depend on how every other agent is assigned and routed, would yield a better final outcome. To this end, we propose an iterative TAPF method that improves target assignments by calibrating travel cost estimates from fast, suboptimal MAPF feedback. Experiments show that our method produces solutions close to optimal on small instances and outperforms existing planners in solution quality on larger ones.
