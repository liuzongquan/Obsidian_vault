---
title: "Near-Quadratic Sample Compression for All VC Classes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25011"
tags: ["样本压缩", "VC维", "学习理论"]
---

# Near-Quadratic Sample Compression for All VC Classes

证明弱样本压缩猜想，为任意VC维d的二分类概念类构造O(d^2 log^2 d)大小的样本压缩方案。

[阅读原文](https://arxiv.org/abs/2611.25011)

## 内容

arXiv:2611.25011v1 Announce Type: cross
Abstract: The sample compression conjecture is a longstanding open problem in learning theory, originating in the work of Littlestone and Warmuth in the 1980s. At its heart is a connection between simplification and generalization: if a predictor consistent with a training sample is defined using only a small part of that sample, then it is likely to generalize. Sample compression schemes formalize this idea, and many natural learning algorithms can be analyzed this way.
The sample compression conjecture of Floyd and Warmuth (1995) asserts that every binary concept class of VC dimension $d$ admits a sample compression scheme of size $O(d)$; a weaker conjecture asks only for size polynomial in $d$. Both have remained open: the first bound depending only on $d$, due to Moran and Yehudayoff (2016), is exponential in $d$. We prove the weaker conjecture by constructing a sample compression scheme of size $O(d^2 \log^2 d)$.
