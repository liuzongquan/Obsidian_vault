---
title: "LinCbO for data with grades: computing the Duquenne-Guigues basis of a fuzzy formal context"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00014"
tags: ["LinCbO", "模糊形式概念", "Duquenne-Guigues"]
---

# LinCbO for data with grades: computing the Duquenne-Guigues basis of a fuzzy formal context

将LinCbO扩展至模糊形式背景，计算Duquenne-Guigues基并中位提速15倍。

[阅读原文](https://arxiv.org/abs/2612.00014)

## 内容

arXiv:2612.00014v1 Announce Type: cross
Abstract: We adapt LinCbO, our fast algorithm for computing the Duquenne-Guigues basis of a formal context, to contexts with graded attributes over a finite residuated lattice of truth degrees with globalization as the truth-stressing hedge. The adaptation represents graded attribute sets by crisp sets of attribute-degree pairs. The tree traversal and the canonicity test of CbO then carry over from the ordinary setting, while the closures are computed by an extended version of Belohlavek & Vychodil's graded LinClosure. We prove the correctness of the algorithm, including the behavior of the incrementally built theory on the candidates rejected by the canonicity test. Furthermore, we show that the strict-subsethood bookkeeping of graded LinClosure (the fuzzy-set cardinalities and the waitlist) is unnecessary in this computation, and that no part of the approach requires the scale to be linearly ordered. Linearity only affects the efficiency of the closure data structures, and the extra cost of a non-linear scale is bounded by its width. The LCM-like pruning techniques of LinCbO transfer as well. On real datasets scaled ordinally into grades, the algorithm computes the basis faster than the state of the art (graded NextClosure with graded LinClosure) by a median factor of 15, and the factor grows with the size of the computed basis.
