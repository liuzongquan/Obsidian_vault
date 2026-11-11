---
title: "Trajectory-Regularized Distribution Distillation for One-Step Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12978"
tags: ["TRD", "一步生成", "分布蒸馏"]
---

# Trajectory-Regularized Distribution Distillation for One-Step Generation

提出轨迹正则化分布蒸馏TRD，用单次前向的动量混合策略兼作生成器与速度估计，SANA与SD3.5上优于基线。

[阅读原文](https://arxiv.org/abs/2611.12978)

## 内容

arXiv:2611.12978v1 Announce Type: cross
Abstract: Distilling flow matching models for one-step generation generally follows two paradigms. Trajectory alignment supervises the student with the teacher's probability flow ODE, but its performance degrades under very small sampling budgets. Distribution matching directly optimizes the generated distribution, but estimating its reverse Kullback-Leibler gradient typically requires a separate network to track the evolving student score. We propose trajectory-regularized distribution distillation (TRD), which combines distribution-level and trajectory-level supervision through a momentum-mixture policy predicted in a single student forward pass. This policy serves simultaneously as a one-step generator, an estimator of the student's marginal velocity that removes the need for a second trainable network in distribution matching, and a closed-form time-dependent velocity field supervised along the teacher ODE trajectory. Experiments on SANA-1.6B and Stable Diffusion 3.5 show that TRD outperforms representative consistency and distribution matching baselines in generation quality and training efficiency for both one-step and few-step generation, with a trade-off in sample diversity.
