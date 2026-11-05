---
title: "Noise-regularized training of quantum circuit Born machines under a finite shot budget"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06630"
tags: ["QCBM", "噪声正则", "GENIE"]
---

# Noise-regularized training of quantum circuit Born machines under a finite shot budget

研究量子线路Born机在有限采样预算下的噪声正则化，提出GENIE自适应噪声选择框架。

[阅读原文](https://arxiv.org/abs/2611.06630)

## 内容

arXiv:2611.06630v1 Announce Type: cross
Abstract: Quantum circuit Born machines (QCBMs) can learn distributions that are hard to sample from classically, but their value depends on generalizing from finite training data. Here, we study how hardware noise affects this generalization. We show that, for any noise process, the generalization gap of a QCBM trained with the maximum mean discrepancy is bounded by the complexity of the distributions the noisy model can reach. Scrambled local Pauli noise contracts this complexity but biases the model towards the uniform distribution, so residual noise acts as a regularizer whose optimal strength can be intermediate. We propose GENIE, a framework that realizes a chosen noise level with capped error mitigation and selects it during training from held-out data within a fixed execution budget, with provably bounded regret. In simulations on synthetic and census data, GENIE stays close to the best of four noise-control strategies, whereas every fixed noise level falls short in many settings.
