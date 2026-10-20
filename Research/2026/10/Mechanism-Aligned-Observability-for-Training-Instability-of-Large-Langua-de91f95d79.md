---
title: "Mechanism-Aligned Observability for Training Instability of Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.28116"
tags: ["训练不稳定", "可观测性", "MoE路由"]
---

# Mechanism-Aligned Observability for Training Instability of Large Language Models

提出机制对齐可观测性原则，为FlashAttention与MoE路由设计监控器，在全局指标恶化前检测故障。

[阅读原文](https://arxiv.org/abs/2606.28116)

## 内容

arXiv:2606.28116v3 Announce Type: replace
Abstract: Frontier large language model training consumes massive accelerator fleets over long wall-clock times, making stability failures extremely costly. However, global symptoms such as loss divergences often emerge only after the underlying fault has already affected the training dynamics, further increasing the sunk compute. In which internal representation can a training fault become persistently and interpretably observable before it appears in global training metrics? We propose a mechanism-aligned principle for training observability: identify the internal state into which a fault is persistently written, derive the structure induced by its mechanism, and construct monitors in representations aligned with the computation of the affected module. For FlashAttention, we show that biased backward errors accumulate into a persistent low-dimensional structure in weight updates, producing spectral concentration. For MoE routers, we characterize routing dynamics through per-token routing behavior rather than parameter similarity, which may change without altering the routing function. Experiments show that the two monitors respond selectively to changes in their corresponding modules, before degradation becomes visible in global training metrics.
