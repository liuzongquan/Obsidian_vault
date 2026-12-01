---
title: "Average-Case Lower Bounds For Sparse-Attention LLMs (Or: Why Open-Source LLMs Are Falling Behind?)"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39147"
tags: ["稀疏注意力", "下界", "DeepSeek DSA"]
---

# Average-Case Lower Bounds For Sparse-Attention LLMs (Or: Why Open-Source LLMs Are Falling Behind?)

证明动态Top-k稀疏注意力在Andreev函数上存在平均情形下界，指出稀疏Transformer的表征瓶颈。

[阅读原文](https://arxiv.org/abs/2611.39147)

## 内容

arXiv:2611.39147v1 Announce Type: cross
Abstract: Since DeepSeek-V3.2 introduced DeepSeek Sparse Attention (DSA) in September~2025, dynamic Top-$k$ sparse attention has swept across the open-weight LLM ecosystem (DeepSeek through V4.1, GLM, MiniMax, Qwen, Hunyuan, and Kimi) for its long-context efficiency. Yet since mid-2026, open-source frontier progress has visibly plateaued, opening a widening capability gap behind leading closed-source models.
We show that sparse attention imposes a fundamental representational bottleneck. We formulate a general model of multi-layer dynamic Top-$k$ sparse attention, dubbed the \emph{Sparse Transformer}, allowing arbitrary scoring and hidden-state updates (subsuming DSA, blockwise indexers, sliding-window hybrids, softmax attention, etc). On Andreev's function over $n$ uniformly random bits (which is computable with $100\%$ accuracy by a $2$-layer Full Attention Transformer of dimension $O(\log n)$), we prove an unconditional \emph{average-case} lower bound for sparse attention. In particular, for any constant depth $L \ge 2$, polylogarithmic hidden-state bit capacity, and $O(1)$ indexers per layer, no $L$-layer Sparse Transformer achieves accuracy better than $\frac{1}{2} + n^{-\Omega(1)}$ even at sparsity $k = n^{\alpha}$ for any constant $\alpha < \frac{1}{L-1}$.
Technically, our proof combines Andreev's random-restriction compression framework with a \emph{Top-$k$ Switching Lemma} generalizing H\aa stad's Switching Lemma and a final-layer constant-key pruning argument.
