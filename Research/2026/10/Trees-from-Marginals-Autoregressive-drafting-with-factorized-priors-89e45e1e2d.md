---
title: "Trees from Marginals: Autoregressive drafting with factorized priors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.06763"
tags: ["Weaver", "投机解码", "SGLang"]
---

# Trees from Marginals: Autoregressive drafting with factorized priors

Weaver用因子化草稿模型的top-K边际构建自回归提议树，实现4.08倍解码加速并超过DFlash基线16.3%。

[阅读原文](https://arxiv.org/abs/2607.06763)

## 内容

arXiv:2607.06763v3 Announce Type: replace-cross
Abstract: Speculative decoding greatly increases the interactivity of autoregressive language models by trading off computation for extra tokens generated in a single forward pass. Factorized draft models are especially efficient because they predict future-token marginals in parallel, but their independence assumption causes acceptance rates to degrade sharply as the speculative budget grows. We analyze this limitation and introduce Weaver, a lightweight autoregressive adapter that constructs proposal trees from the top-K marginals of a factorized drafter. Weaver restores conditional dependencies between proposed tokens while avoiding a full-vocabulary projection. To support fast verification for models with Gated Delta Net layers, we derive a rollback-free tree-verification algorithm and implement optimized CUDA kernels in SGLang. By combining these model and systems contributions we achieve a 4.08-fold speedup over autoregressive decoding, and outperform a highly optimized DFlash baseline by 16.3%.
