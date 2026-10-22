---
title: "Understanding Target Probability Reuse in Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29210"
tags: ["推测解码", "目标概率复用", "树选择"]
---

# Understanding Target Probability Reuse in Speculative Decoding

研究推测解码中目标概率复用，发现提前计算下一上下文分布可改进树分配和接受率。

[阅读原文](https://arxiv.org/abs/2610.29210)

## 内容

arXiv:2610.29210v1 Announce Type: new
Abstract: Speculative decoding uses a target model to verify a tree of draft tokens in parallel. We study whether the resulting next-token distributions can help select the next tree. For unrestricted target models, we show that guaranteed exact reuse requires a distribution computed at the next round's complete context. We characterize when retaining this distribution requires sacrificing accepted tokens and establish conditions under which this loss persists across decoding rounds. Across six targets, we find that reranking first-token branches with a separately computed distribution at the current context improves expected acceptance over draft ranking, especially with small tree budgets. Drawing the first token from this distribution before allocating the tree further improves expected acceptance over pruning a preselected tree, even at equal mean tree size. In our experiments, both selection rules also decode faster than draft ranking when the separate target pass overlaps standalone drafting. Our findings show that making target probabilities available before tree allocation can improve the efficiency of speculative decoding. Our code is available at https://github.com/js-lee-AI/TargetRows.
