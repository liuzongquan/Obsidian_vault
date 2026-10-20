---
title: "Recursive Environment Scaling for General Long-Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16397"
tags: ["RES", "环境扩展", "长程智能体"]
---

# Recursive Environment Scaling for General Long-Horizon Agents

提出递归环境扩展RES在保持任务目标下提升基准难度，六个模型成功率下降57-77点，用其轨迹微调在九项比较中提升7-14.6点。

[阅读原文](https://arxiv.org/abs/2610.16397)

## 内容

arXiv:2610.16397v2 Announce Type: replace
Abstract: We study environment scaling as a way to increase agent-benchmark difficulty while holding core task objectives fixed. Our framework, Recursive Environment Scaling (RES), transforms existing benchmark environments while preserving their objectives and completion requirements. A proposer changes information access, resource relations, and execution dependencies; execution-grounded checks validate the resulting candidate, and accepted changes are inherited across rounds. This produces related environments for paired evaluation and training-trajectory collection. Experiments on 294 initial tasks from three benchmarks show lower task success for all six evaluation models, with decreases of 57.14--77.14 percentage points on Claw-Eval-Live. With equal trajectory counts and identical optimization settings, fine-tuning on RES trajectories outperforms original-trajectory SFT in all nine model--benchmark comparisons by 7.00--14.61 percentage points. Ablations identify recursive inheritance and dependency composition as important contributors to increased difficulty. Together, these results support environment scaling for both agent evaluation and training.
