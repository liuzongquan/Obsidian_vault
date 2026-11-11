---
title: "Linear-time Minimum Bayes Risk Decoding with Reference Aggregation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2402.04251"
tags: ["MBR解码", "线性复杂度", "参考聚合"]
---

# Linear-time Minimum Bayes Risk Decoding with Reference Aggregation

用聚合参考表示近似成对效用，将最小贝叶斯风险解码复杂度从O(n²)降至O(n)并基本保留质量增益。

[阅读原文](https://arxiv.org/abs/2402.04251)

## 内容

arXiv:2402.04251v3 Announce Type: replace
Abstract: Minimum Bayes Risk (MBR) decoding is a text generation technique that has been shown to improve the quality of machine translations, but is expensive, even if a sampling-based approximation is used. Besides requiring a large number of sampled sequences, it requires the pairwise calculation of a utility metric, which has quadratic complexity. In this paper, we propose to approximate pairwise metric scores with scores calculated against aggregated reference representations. This changes the complexity of utility estimation from $O(n^2)$ to $O(n)$, while empirically preserving most of the quality gains of MBR decoding. We release our source code at https://github.com/ZurichNLP/mbr
