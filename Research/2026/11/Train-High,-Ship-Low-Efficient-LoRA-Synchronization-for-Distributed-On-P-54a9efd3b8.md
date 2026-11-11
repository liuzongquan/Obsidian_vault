---
title: "Train High, Ship Low: Efficient LoRA Synchronization for Distributed On-Policy Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13306"
tags: ["HiLo", "LoRA同步", "梯度压缩"]
---

# Train High, Ship Low: Efficient LoRA Synchronization for Distributed On-Policy Post-Training

提出HiLo用压缩梯度分发加本地优化器重放替代LoRA传输，仅传1.6%字节并使更新加速最多2.2倍。

[阅读原文](https://arxiv.org/abs/2611.13306)

## 内容

arXiv:2611.13306v1 Announce Type: cross
Abstract: Transmitting LoRA adapters to rollout workers can bottleneck distributed on-policy post-training over bandwidth-constrained networks. Lowering the training rank may limit the capacity a workload needs, while adaptive optimizer updates are difficult to compress. Rollout workers can instead reconstruct updates from gradients by maintaining replicated optimizer states. We introduce HiLo, a compressor-agnostic framework that replaces parameter transmission with compressed gradient dissemination and local optimizer replay. By applying the same decoded gradients, the learner and workers maintain consistent policy states at the same version under reproducible execution. We further develop Spar, a budget-aware gradient compressor that combines spectral truncation, adaptive rank allocation and error feedback to decouple training rank from communication cost. Experiments across on-policy distillation and reward-guided post-training show that HiLo with Spar maintains learning quality close to full synchronization while transmitting as little as 1.6% of the adapter bytes, and accelerates end-to-end updates by up to $2.2\times$ under bandwidth constraints.
