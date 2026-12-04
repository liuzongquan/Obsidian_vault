---
title: "Generative Multi-Label Image Classification Using a Fixed-Routing Mixture of Experts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05171"
tags: ["多标签分类", "混合专家", "固定路由"]
---

# Generative Multi-Label Image Classification Using a Fixed-Routing Mixture of Experts

FR-MoE按标签共现统计预分配专家实现固定路由，避免路由不稳定与负载均衡损失，四个基准表现有竞争力。

[阅读原文](https://arxiv.org/abs/2612.05171)

## 内容

arXiv:2612.05171v1 Announce Type: new
Abstract: Multi-Label Image Classification (MLIC) aims to predict multiple semantic labels for a given image. Existing methods typically model label dependencies within a unified parameter space using graph-based or attention-based architectures. However, diverse label co-occurrence patterns exhibit distinct semantic structures and statistical properties, making them difficult to capture within a single shared parameter space. To address this issue, we propose a generative MLIC framework based on Fixed-Routing Mixture-of-Experts (FR-MoE), which explicitly models label co-occurrence through expert specialization. Specifically, we replace Feed-Forward Network layers in the Transformer with multiple independent experts and pre-assign correlated labels to the same expert according to label co-occurrence statistics. Unlike conventional Mixture-of-Experts (MoE) methods relying on learnable dynamic routing, FR-MoE adopts a deterministic routing strategy defined before training, avoiding routing instability and eliminating the need for auxiliary load-balancing losses. This design improves optimization stability while maintaining strong modeling capability. Furthermore, we investigate the influence of expert scale and model capacity in generative MLIC. Results show that increasing expert capacity significantly improves performance on datasets with large label spaces, demonstrating the effectiveness of MoE in modeling complex label co-occurrence patterns. Based on this observation, we design an expert configuration to balance model capacity and computational efficiency. Experiments on four benchmarks, including VOC, COCO, NUS-WIDE, and VG500, demonstrate that FR-MoE achieves competitive performance across all datasets and improves the modeling of complex label dependencies.
