---
title: "Sparse Text Diffusion under Dual Budgets: Context Connectivity and Expert Activation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41487"
tags: ["文本扩散", "双预算", "专家激活"]
---

# Sparse Text Diffusion under Dual Budgets: Context Connectivity and Expert Activation

把长上下文扩散成本拆为注意力边与专家激活两类预算，分析稀疏专家配置在16K长度内的收益与随长度退化。

[阅读原文](https://arxiv.org/abs/2610.41487)

## 内容

arXiv:2610.41487v1 Announce Type: cross
Abstract: Long-context diffusion repeatedly pays for both token interaction and feed-forward computation. We formulate these costs as two separate budgets: the edges available to an attention graph and the experts activated for each token. This view connects local, dilated, and global attention with conditional expert computation without assuming that sparsity alone preserves document-level information. We specify normalized masked attention, distinguish denoising depth from sampling iterations, and derive graph and compute bounds. A reported sparse-expert configuration, denoted DualBudget, is analyzed across scientific summarization, multi-hop question answering, dialogue, and sentence-pair prediction. All supplied table measurements are retained. The length study shows gains over the listed baselines through 16K, together with measurable degradation as length increases. Ablations reveal mixed changes across the three reported scores, while the cost record indicates a 20% reduction relative to DiffuSeq under an unspecified timing convention. The analysis separates these observations from unmeasured claims about training speed, absorbing states, global coherence, and deployment memory.
