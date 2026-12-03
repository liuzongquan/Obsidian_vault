---
title: "LinCbO for data with grades: computing the Duquenne-Guigues basis of a fuzzy formal context"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00014"
tags: ["LinCbO", "形式概念分析", "模糊属性"]
---

# LinCbO for data with grades: computing the Duquenne-Guigues basis of a fuzzy formal context

论文将LinCbO扩展到带等级属性形式背景，计算模糊Duquenne-Guigues基并较基线中位快9.8倍。

[阅读原文](https://arxiv.org/abs/2612.00014)

## 内容

arXiv:2612.00014v2 Announce Type: replace-cross
Abstract: We adapt LinCbO, our fast algorithm for computing the Duquenne-Guigues basis of a formal context, to contexts with graded attributes over a finite residuated lattice with globalization. Graded attribute sets are represented by crisp sets of attribute-degree pairs, so the tree traversal and the canonicity test of CbO carry over unchanged, while the closures are computed by an extended version of Belohlavek & Vychodil's graded LinClosure. We prove the correctness of the algorithm, including the behavior of the incrementally built theory on the rejected candidates. We observe that the strict-subsethood bookkeeping of graded LinClosure is unnecessary in the lectic enumeration of the basis, and that the approach does not require a linearly ordered scale: buckets indexed by the degrees replace the sorted lists without increasing the complexity bound of the linear case. The LCM-like pruning of LinCbO transfers as well. On real datasets scaled ordinally into grades, the algorithm is faster than the graded NextClosure with graded LinClosure and an early stop by a median factor of 9.8 (3 to 25 on runs of at least 100 ms). A controlled ablation shows that the reuse of the counters is decisive: without it, our CbO traversal is slower than the baseline. We show that the graded basis is the ordinary basis of the thresholded binary table relative to background implications, so that the ordinary LinCbO with these implications computes it as well, already 4.9 times faster than the baseline; the graded algorithm is faster by a median factor of 2.0 (and by 1.5 to 1.7 when LinCbO uses the best of ten orders of the columns), and by 2.2 than our own code on the thresholded table with explicit background implications. On random contexts over chains and non-linear lattices, this advantage grows with the height of the lattice, up to 8.4 for a chain with 17 degrees.
