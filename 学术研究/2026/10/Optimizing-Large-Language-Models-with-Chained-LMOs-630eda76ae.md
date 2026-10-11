---
title: "Optimizing Large Language Models with Chained LMOs"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10975"
tags: ["TensorChain", "Muon", "优化器"]
---

# Optimizing Large Language Models with Chained LMOs

提出链式LMO统一框架并设计TensorChain优化器，Qwen3预训练中平均节省9.6% token。

[阅读原文](https://arxiv.org/abs/2610.10975)

## 内容

arXiv:2610.10975v1 Announce Type: cross
Abstract: Muon has motivated a growing family of optimizers that compose multiple matrix normalizations, but these methods remain fragmented and lack a unified perspective. We introduce chained linear minimization oracles (chained LMOs), which cast these methods as compositions of LMOs. Despite their empirical success, many chains fall outside the standard LMO framework and can diverge on smooth convex objectives. To explain why composition can nevertheless help, we turn to linear associative memory and show that chaining can improve over Muon under anisotropic embeddings. Empirically, we propose TensorChain, a novel optimizer within the framework that stacks compatible weight matrices across different layers and normalizes the 3d tensor across its axes. In Qwen3 0.6B and 1.7B pretraining, TensorChain outperforms all chained baselines in average token efficiency, with average token savings of 9.6% over Muon at matched validation loss.
