---
title: "Two-Stage Post-Training for Flow-Based Embodied Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31850"
tags: ["具身模型", "MOPD", "流匹配"]
---

# Two-Stage Post-Training for Flow-Based Embodied Foundation Models

提出两阶段后训练：先用多教师在线蒸馏整合专家能力，再只对失败轨迹做教师加权RL。

[阅读原文](https://arxiv.org/abs/2611.31850)

## 内容

arXiv:2611.31850v1 Announce Type: cross
Abstract: Large-scale pretraining provides embodied models with general capabilities, but reliable task execution still requires post training. In multitask settings, supervised fine-tuning (SFT) faces distribution mismatch between training and deployment, whereas reinforcement learning (RL) is limited by sparse rewards and uneven learning progress across tasks. Multi-teacher on policy distillation (MOPD) consolidates expert capabilities through dense supervision on the model's own trajectories, but achieving performance beyond the teachers remains challenging. We propose a two-stage post training framework for flow-based embodied models, constructing distillation objectives from the velocity regression formulation of conditional flow matching. Stage 1 efficiently consolidates expert capabilities through MOPD. Stage 2 combines RL with teacher distillation that weights velocity errors according to the sampling noise, where distillation is restricted to failed trajectories to supplement sparse rewards with dense guidance without directly constraining successful behaviors. Experiments across multiple models and benchmarks show that the framework outperforms joint SFT and exceeds the corresponding teachers' aggregate success rates. Sample efficiency comparisons show higher success rates than direct RL with fewer environment interactions.
