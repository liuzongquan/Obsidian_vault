---
title: "FN-Prune: Training-Free Expert Pruning with Finite RMSNorm Perturbations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31747"
tags: ["FN-Prune", "专家剪枝", "MoE"]
---

# FN-Prune: Training-Free Expert Pruning with Finite RMSNorm Perturbations

提出免训练MoE专家剪枝准则FN-Prune，以去除专家对下一RMSNorm输出的平方变化打分，50%剪枝下困惑度低于已发表方法并在GSM8K上提升7个点以上。

[阅读原文](https://arxiv.org/abs/2611.31747)

## 内容

arXiv:2611.31747v2 Announce Type: replace
Abstract: Retaining model quality when pruning mixture-of-experts language models depends on which experts are removed. Frequency- and magnitude-based scores measure the expert in isolation and overlook how normalization consumes its contribution, since subtracting one expert changes both the direction of the residual stream and the scale applied to what remains. We propose FN-Prune, a training-free criterion that measures this cost directly. Under the checkpoint's original routing, it subtracts each router-weighted expert contribution and scores the induced squared change in the next RMSNorm output, averaged over all calibration tokens in a single forward pass. Low-scoring experts are then physically deleted at uniform per-layer ratios, roughly halving the materialized footprint at 50% removal while raising generation throughput. At that budget, FN-Prune achieves lower WikiText-2 perplexity than the best published methods on Qwen3, ERNIE, and OLMoE, with a 32% reduction on OLMoE, and improves GSM8K accuracy over the best published methods by 7.5 and 7.0 percentage points on Qwen3 and ERNIE. Across three model families and two removal budgets, these results establish the finite normalized perturbation as an effective training-free basis for expert pruning.
