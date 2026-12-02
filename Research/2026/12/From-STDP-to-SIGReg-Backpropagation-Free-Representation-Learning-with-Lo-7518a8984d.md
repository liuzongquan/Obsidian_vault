---
title: "From STDP to SIGReg: Backpropagation-Free Representation Learning with Local Synaptic Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.21622"
tags: ["STDP", "SIGReg", "无反向传播"]
---

# From STDP to SIGReg: Backpropagation-Free Representation Learning with Local Synaptic Rules

证明受STDP启发的率编码规则与协方差稳态可实现自监督目标的精确梯度，在MNIST等流数据上展示表征几何效果。

[阅读原文](https://arxiv.org/abs/2607.21622)

## 内容

arXiv:2607.21622v2 Announce Type: replace-cross
Abstract: We show that a rate-coded rule inspired by spike-timing-dependent plasticity (STDP$^+$) and covariance homeostasis implement the exact gradient of a self-supervised objective combining temporal prediction with a SIGReg-inspired second-order covariance regularizer. SIGReg tests distributions along random projections; here ``flashlight'' neurons supply variance and covariance feedback. The identity assumes sigmoid local gain and a stop-gradient temporal target. The synaptic updates use local activity and neuron-specific feedback from population statistics. Feedback assumes matched fixed projection weights; learned encoder weights are not transported, and no labels enter the updates. Experiments with label-constructed synthetic and MNIST streams illustrate their complementary effects on representation geometry.
