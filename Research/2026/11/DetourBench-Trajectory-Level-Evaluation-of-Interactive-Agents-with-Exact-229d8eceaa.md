---
title: "DetourBench: Trajectory-Level Evaluation of Interactive Agents with Exact Minimum-Action Bounds"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20844"
tags: ["DetourBench", "轨迹评估", "最小动作下界"]
---

# DetourBench: Trajectory-Level Evaluation of Interactive Agents with Exact Minimum-Action Bounds

提出DetourBench用可穷举环境计算最小动作下界，从轨迹层面区分智能体接近完成与徒劳探索。

[阅读原文](https://arxiv.org/abs/2611.20844)

## 内容

arXiv:2611.20844v1 Announce Type: cross
Abstract: Benchmarks judge language-model agents mainly by whether they reach the correct final state, not by how they got there. Endpoint scoring cannot separate an agent that retrieved exactly the evidence a decision required from one that read most of the environment, nor an agent that never located the evidence from one that stopped a single action short. Settling this needs a reference cost, and authored solutions establish only that a task is solvable, not that no shorter route exists.
We present DetourBench, which constrains the environment until that minimum is computable. Each task is a finite, partially observable transition system with unit-cost accesses whose resources become globally addressable after discovery. Exhaustive search yields the full-information minimum action count $L\_0$ with a replayable witness; from graph-recoverable terminal states it also yields exact residual work $R\_T$, which separates an episode that stopped one access short from one that wandered, while an irreversible wrong commitment is recorded as having no finite residual distance rather than assigned one. Success, attainment, residual progress, and normalized detour are reported separately. Across 375 scored episodes --- five model endpoints, 25 integrated tasks, three repeats --- success ranges from 58.7% to 96.0% while conditional attainment ranges from 0.803 to 0.890 and orders the models differently. Among recoverable failures, residual work separates near-complete trajectories from costly incompletion and from irreversible commitment. We open-source the instances, oracle witnesses, and evaluation harness at https://github.com/DatagridsAI/DetourBench.
