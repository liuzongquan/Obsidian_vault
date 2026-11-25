---
title: "MRBench: Benchmarking Physical Necessity Reasoning in Heterogeneous Multi-Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32803"
tags: ["MRBench", "多机器人", "物理必要性"]
---

# MRBench: Benchmarking Physical Necessity Reasoning in Heterogeneous Multi-Robot Manipulation

提出MRBench评估异构多机器人操作中的物理必要性推理，并给出MRScissors团队选择方法。

[阅读原文](https://arxiv.org/abs/2611.32803)

## 内容

arXiv:2611.32803v1 Announce Type: cross
Abstract: Recent advances in multi-robot manipulation have shown how robots can collaborate to accomplish complex tasks. However, successful coordination does not reveal which robots are actually needed. The same task may require different teams as robot capabilities change, resources become unavailable, or objects replace robotic support. We argue that reliable multi-robot manipulation requires physical necessity reasoning: understanding what a task demands, which resources can fulfill those demands, and which are truly necessary. We introduce MRBench, a benchmark for physical necessity reasoning in heterogeneous multi-robot manipulation. It comprises eight tasks with distinct concurrency and reach constraints, each evaluated under five configurations that change the required resources while preserving the task goal. Our evaluation reveals that existing coordination agents perform well with reference teams but struggle when robot embodiments change or passive objects can replace robotic support. To address this gap, we propose MRScissors, which separates task requirements from measured physical capabilities and identifies minimal feasible teams through constrained search. Across two model backbones, MRScissors achieves 85.4% and 91.2% team-selection accuracy, outperforming the strongest baselines by 10.4 and 9.5 points, respectively. Together, these findings expose a critical gap between coordinating robots and understanding their physical necessity.
