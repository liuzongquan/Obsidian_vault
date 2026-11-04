---
title: "P$^2$-MOPD: Accelerating Multi-Teacher On-Policy Distillation via Parameter Priors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03953"
tags: ["P^2-MOPD", "多教师蒸馏", "任务算术"]
---

# P$^2$-MOPD: Accelerating Multi-Teacher On-Policy Distillation via Parameter Priors

提出P^2-MOPD联合优化混合系数与学生权重，1.7B模型平均恢复率94.7%，高于MOPD的80.9%且训练步数减半。

[阅读原文](https://arxiv.org/abs/2611.03953)

## 内容

arXiv:2611.03953v1 Announce Type: cross
Abstract: Multi-teacher on-policy distillation consolidates expert capabilities by supervising student-generated trajectories, whereas task arithmetic offers a training-free alternative through linear parameter combinations. We view the linear combination of student and expert parameters as a single differentiable model and propose P$^2$-MOPD, which jointly optimizes the mixing coefficients and the student weights under the same on-policy distillation objective. Unlike task arithmetic, which stays within the span of the frozen student and expert parameters for any choice of merging coefficients, P$^2$-MOPD keeps the student trainable, so the experts act as parameter priors without confining it to this span. Across four domains at 1.7B and 4B scales, P$^2$-MOPD achieves faster and more balanced recovery than MOPD from the same initialization, surpassing its final average recovery in half the training steps. At the end of training, our 1.7B model reaches 94.7% average recovery, versus 80.9% for MOPD.
