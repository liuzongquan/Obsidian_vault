---
title: "cuArms: GPU-Accelerated Conflict-Based Planning for Multi-Arm Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36250"
tags: ["cuArms", "多机械臂", "GPU规划"]
---

# cuArms: GPU-Accelerated Conflict-Based Planning for Multi-Arm Manipulation

cuArms用GPU并行冲突规划与可复用路线图，实现多机械臂任务分配、调度与运动联合优化。

[阅读原文](https://arxiv.org/abs/2610.36250)

## 内容

arXiv:2610.36250v1 Announce Type: cross
Abstract: Multi-arm manipulation has the potential to dramatically improve the throughput, efficiency, and dexterity of many manipulation tasks. Recent work coordinates multiple robot arms in a shared workcell by allocating and scheduling tasks for greater parallelism, jointly planning multi-arm motions, or directly learning multi-arm policies. So far, these approaches are either too slow, rely on domain-specific assumptions, or scale poorly with the number of robots and task horizon. Thus, we introduce cuArms, a conflict-based planner co-designed with GPU parallelism that efficiently decomposes the search space using reusable multi-modal roadmaps for individual robots and resolves conflicts and deadlocks through a lazy search. To jointly optimize task assignment, schedules, motions, and manipulation skills, we integrate a high-level scheduler that proposes candidate skeletons for cuArms to ground into coordinated manipulation plans. Experimental results show that our method establishes a new state of the art, with real-time initial solutions and anytime improvements in both motion quality and scheduling, without days of domain-specific training required by learning approaches. Videos of both simulated and real-world industrial tasks are available on https://cuarms.github.io/.
