---
title: "Uncovering and Fixing Collider Bias in Bayesian PINNs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11737"
tags: ["B-PINN", "Collider偏差", "贝叶斯"]
---

# Uncovering and Fixing Collider Bias in Bayesian PINNs

揭示贝叶斯物理信息神经网络因碰撞结构产生后验偏差，提出层次链模型配合粒子MCMC加以修复。

[阅读原文](https://arxiv.org/abs/2610.11737)

## 内容

arXiv:2610.11737v2 Announce Type: replace-cross
Abstract: Bayesian physics-informed neural networks (B-PINNs) are a popular framework for parameter and state inference from sparse or noisy observations. They are commonly formulated via a collider structure, in which physical and trajectory parameters are assumed to be a priori independent and become coupled through virtual likelihoods on differential-equation residuals that enforce physical consistency. We show that this modeling choice can induce severe systematic bias in the posterior over physical parameters: even when the prior is favorably centered on the ground-truth parameters, the resulting posterior can drift away and concentrate far from them. As a remedy, we advocate a hierarchical chain model in which physics generates trajectories, which in turn generate observations. The chain model does not suffer from this posterior bias, but it poses a harder, so-called doubly intractable, inference problem due to a physics-dependent normalization constant. This challenge can be resolved by discretizing the underlying stochastic dynamics, after which the chain posterior can be sampled exactly with particle MCMC. We identify two distinct mechanisms characterizing the collider bias, derive analytical approximations of their magnitudes, and establish diagnostic criteria for predicting when standard B-PINNs remain reliable. Experiments confirm the predicted bias and show that the chain formulation successfully avoids it.
