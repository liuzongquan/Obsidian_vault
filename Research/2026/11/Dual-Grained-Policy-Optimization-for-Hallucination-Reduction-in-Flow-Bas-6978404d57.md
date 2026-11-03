---
title: "Dual-Grained Policy Optimization for Hallucination Reduction in Flow-Based RL"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.03425"
tags: ["DGPO", "幻觉缓解", "流模型RL"]
---

# Dual-Grained Policy Optimization for Hallucination Reduction in Flow-Based RL

提出DGPO框架，通过动态粒度采样和一致性策略梯度降低流模型强化微调中的视觉幻觉。

[阅读原文](https://arxiv.org/abs/2602.03425)

## 内容

arXiv:2602.03425v2 Announce Type: replace
Abstract: Reinforcement Fine-Tuning (RFT) on flow-based models is crucial for alignment. However, they often introduce visual hallucinations like over-optimized details and semantic misalignment. This work explains why visual hallucinations arise and shows how to reduce them. We first investigate RFT methods from a unified perspective and trace hallucinations to two mechanisms. Limited exploration from stochastic differential equation (SDE) rollouts yields detail-dominated within-group differences, leading to fine-grained optimization that over-emphasizes local details and neglects global semantics. Trajectory imitation writes reward-selected SDE noise into the velocity field, leading to inconsistent optimization that degrades cross-step consistency. Building on this, we propose DGPO, a general framework to mitigate hallucinations. Specifically, we design Dynamic Granularity Rollout (DGR) to balance global semantics and local details by dynamically scheduling noise sources. We then introduce a Consistent Policy Gradient Optimization that preserves the consistency by aligning the policy with a more stable prior. Experiments show that DGPO reduces low-/high-level hallucinations by 49%/38% and improves the average of out-of-domain (OoD) metrics by +4.9% on FLUX.1.dev, compared with the baseline's -0.7%. Project page: https://xiaofeng-tan.github.io/projects/ConsistentRFT/
