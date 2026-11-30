---
title: "Structured Token Statistics Transformer: Linear-Time Attention via Tighter Coding-Rate Bounds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37614"
tags: ["SToST", "线性注意力", "编码率界"]
---

# Structured Token Statistics Transformer: Linear-Time Attention via Tighter Coding-Rate Bounds

提出SToST，在小组内保留联合矩，给出更紧编码率上界；CIFAR-10从86.42%升至86.81%。

[阅读原文](https://arxiv.org/abs/2611.37614)

## 内容

arXiv:2611.37614v1 Announce Type: new
Abstract: Token Statistics Transformer (ToST) obtains linear-time attention by summarizing projected tokens through coordinatewise second moments. This efficient statistic omits cross-coordinate moments: for fixed projections and memberships, different joint second-order structures can produce the same diagonal filter. Its coding-rate upper bound is tight only when the projected group moments are diagonal, a condition that a shared learned basis need not satisfy for each input. We introduce Structured Token Statistics Transformer (SToST), which retains joint moments within small feature-coordinate groups. Applying the Hadamard--Fischer inequality yields a coding-rate upper bound that is no looser than ToST's diagonal surrogate under matched projections and memberships, and strictly tighter when a retained within-group off-diagonal moment is nonzero. A gradient step produces Structured Token Statistics Attention (STSA), replacing scalar coordinate gates with small positive definite linear solves. Singleton groups recover the theoretical ToST operator. Group sizes may differ; when their maximum size is bounded independently of sequence length and head width, the statistical core retains ToST's $O(np)$ time and $O(p)$ statistics storage, with additional constant overhead. In single-run size-two-group pilots, SToST improves CIFAR-10 accuracy from 86.42% to 86.81% and reduces WikiText-2 test perplexity from 326.09 to 318.91, with higher measured training time in both settings. The resulting architecture preserves selected cross-coordinate statistics without introducing token-pair attention.
