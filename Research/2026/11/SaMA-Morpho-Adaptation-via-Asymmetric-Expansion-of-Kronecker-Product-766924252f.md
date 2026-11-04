---
title: "SaMA: Morpho Adaptation via Asymmetric Expansion of Kronecker Product"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04462"
tags: ["SaMA", "PEFT", "Kronecker积"]
---

# SaMA: Morpho Adaptation via Asymmetric Expansion of Kronecker Product

基于Kronecker积非对称扩展的PEFT方法，可实现从低秩到满秩，并在推理基准上优于强基线。

[阅读原文](https://arxiv.org/abs/2611.04462)

## 内容

arXiv:2611.04462v1 Announce Type: cross
Abstract: Low-rank adaptation (LoRA) has attracted significant attention in the parameter-efficient fine-tuning (PEFT) landscape. However, its design suffers from two fundamental limitations. First, its invariance manifold induces flat directions in the loss landscape, creating an optimization bottleneck for adaptive optimizers. Second, its effective rank scales only linearly with the parameter budget. In this paper, we propose Scalable Morpho Adaptation (SaMA), a PEFT method grounded in a principled generalization of the Kronecker product. By relaxing the shared-block constraint in the perfect-shuffle factorization, SaMA spans from low to full rank and achieves a practical rank that scales quadratically with the parameter budget, up to full-rank. Furthermore, we show that its invariance manifold collapses to a diagonal group, making it structurally more optimizer-friendly. Empirically, SaMA consistently outperforms strong PEFT baselines on commonsense and arithmetic reasoning benchmarks while being more parameter-efficient.
