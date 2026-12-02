---
title: "PureLoRA+: Rethinking Joint Training for Multimodal Continual Instruction Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00077"
tags: ["PureLoRA+", "多模态持续学习", "专家路由"]
---

# PureLoRA+: Rethinking Joint Training for Multimodal Continual Instruction Tuning

提出PureLoRA+，独立训练专家并用白化原型匹配与路由校准组合。

[阅读原文](https://arxiv.org/abs/2612.00077)

## 内容

arXiv:2612.00077v1 Announce Type: cross
Abstract: Full-data joint training is commonly regarded as a performance upper bound for multimodal continual instruction tuning (MCIT). We revisit this view by comparing a shared adapter, jointly trained experts, and independently trained experts under the same LoRA parameter budget. Surprisingly, the simple PureLoRA baseline can outperform joint training by learning task-specific adaptations separately and combining experts through soft routing only at inference. Through update interventions and training trajectories, we reveal two costs of joint optimization: cross-task update interference and asynchronous learning progress. Fixed-pool routing comparisons further show that expert matching and weight allocation jointly affect generation quality. These findings motivate PureLoRA+, which improves how independently learned experts are retained and composed. Expert Checkpoint Selection retains a suitable state for each task based on validation generation quality. Whitened Prototype Matching estimates within-task covariance to improve prototype matching. Routing Scale Calibration solves a one-dimensional convex problem to calibrate the concentration of expert weights. The two routing components share a compact frozen-feature buffer; calibration requires neither raw-image replay nor generative-model forward passes. On the 34-task FLEX benchmark, PureLoRA+ achieves a MacroScore of 59.80, exceeding one- and three-epoch PureLoRA by 5.21 and 1.90 points, respectively. UCIT and TriGap show limited routing gains under near-saturated expert matching. The routing components also improve SAME and DISCO with little additional computation or storage.
