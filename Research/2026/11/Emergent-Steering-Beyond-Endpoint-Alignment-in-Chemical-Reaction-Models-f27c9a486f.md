---
title: "Emergent Steering Beyond Endpoint Alignment in Chemical Reaction Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21423"
tags: ["UniRxnAxis", "化学反应预测", "潜空间分解"]
---

# Emergent Steering Beyond Endpoint Alignment in Chemical Reaction Models

提出统一正反向合成框架，把潜空间位移分解为端点平行与正交残差，发现对预测起实质作用的“涌现引导”。

[阅读原文](https://arxiv.org/abs/2611.21423)

## 内容

arXiv:2611.21423v1 Announce Type: cross
Abstract: Machine learning models for chemical reaction prediction are usually evaluated by endpoint accuracy, but endpoint correctness alone does not reveal how a model represents chemical transformation or why it fails. We introduce UniRxnAxis, a unified forward-retrosynthesis framework that models both tasks as direction-conditioned endpoint redistribution in a shared latent space. By aligning source states, transformed states, and encoded target endpoints, UniRxnAxis enables directional auditing of learned latent updates. This shared latent geometry allows the learned displacement (from the encoder source state $S\_0$ to the decoder-facing transformed state $S\_1$) to be decomposed into an endpoint-parallel component and an endpoint-orthogonal residual, which we call emergent steering. Our evaluation shows that emergent steering is functionally important: in retrosynthesis, it recovers most of the model's utility, remains effective under random, shuffled, and prototype controls, and directly affects which bond edits are promoted or suppressed. The residual-over-parallel ordering persists across alignment strengths, after decoder-interface calibration, against angle-matched random axes, and in a second graph-edit architecture, although its magnitude depends on the reference axis and optimization. The decomposition also supports a proxy taxonomy of model-side failures, showing how reaction models can be audited beyond endpoint accuracy.
