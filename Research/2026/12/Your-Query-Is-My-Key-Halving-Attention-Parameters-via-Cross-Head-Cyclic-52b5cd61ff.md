---
title: "Your Query Is My Key: Halving Attention Parameters via Cross-Head Cyclic Rings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38680"
tags: ["跨头循环", "QK参数减半", "多头注意力"]
---

# Your Query Is My Key: Halving Attention Parameters via Cross-Head Cyclic Rings

提出跨头循环共享QK投影以减半query-key参数，小规模实验中保持竞争力但未证一般优势。

[阅读原文](https://arxiv.org/abs/2611.38680)

## 内容

arXiv:2611.38680v2 Announce Type: replace
Abstract: In multi-head self-attention, the logits depend solely on the bilinear product $U\_h = W\_{Q,h}W\_{K,h}^{\top}$. This creates a $d\_h^{2}$-dimensional gauge redundancy in each head. Thus, we ask: Can we remove half the query-key parameters without losing directional attention? If we keep $W\_{Q,h} = W\_{K,h}$, then it will remove half the parameters, but it will make the score matrix a symmetric positive semidefinite Gram matrix, which cannot express directional retrieval or negative self-scores. In this paper, we first derive the exact identity that comes with this redundancy, and thereafter, we describe the symmetry and sign constraints when we do direct tying. Then, we introduce a cross-head cyclic construction, which utilises only one projection per head and borrows the other from a neighbouring head to calculate the scores, forming a cyclic ring. It will reduce the query-key parameter count, GEMM count, and optimizer states by half. In the experimental part, we have covered associative recall, character-level language modelling, memory use, and some small-scale expressiveness tests. In these tested cases, the cyclic model achieved competitive performance with half the query-key parameters compared to a paired setting. These measurements do not establish any general advantage, but they have shown that the cyclic restriction can retain strong performance at the tested scale.
