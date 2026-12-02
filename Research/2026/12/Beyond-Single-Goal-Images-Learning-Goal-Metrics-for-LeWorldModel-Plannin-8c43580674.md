---
title: "Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01869"
tags: ["LeWorldModel", "目标度量", "世界模型规划"]
---

# Beyond Single Goal Images: Learning Goal Metrics for LeWorldModel Planning

扩展LeWorldModel，学习目标投影度量以支持多成功结果规划；在Push-T、Two-Rooms和OGBench-Cube上成功率分别达90.8%、100%和52.3%。

[阅读原文](https://arxiv.org/abs/2612.01869)

## 内容

arXiv:2612.01869v1 Announce Type: new
Abstract: A single goal image shows both task-relevant information and incidental visual details, although many visually different outcomes may solve the same task. We extend LeWorldModel (LeWM) to plan toward sets of successful outcomes by separating predictive representations from goal-specific cost evaluation. We freeze the encoder and action-conditioned latent dynamics and learn a goal projector, used as either a linear map or a nonlinear network. The distance between a projected latent vector and the mean of projected goal examples defines the planning cost. Training combines compactness of successful examples with distribution regularization, temporal ordering along goal-reaching trajectories, and preferences for demonstrated action sequences over corrupted alternatives. The resulting cost integrates naturally into the existing latent model-predictive-control procedure without modifying the world model. Across three world-model seeds, the nonlinear projector achieves mean success rates of $90.8\%$, $100.0\%$, and $52.3\%$ on Push-T, Two-Rooms, and OGBench-Cube, respectively. It surpasses both single-goal-image LeWorldModel planning and latent 1-nearest-neighbor goal-set planning, improving over the latter by $15.2$, $26.7$, and $10.0$ percentage points under the same evaluation protocol. These results support learning task-specific planning costs while preserving a shared predictive representation.
