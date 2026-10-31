---
title: "Optimizing Incomplete, Large-Scale and Sparse Multi-Graph Matching in Bioimaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2406.18215"
tags: ["多图匹配", "生物成像", "稀疏同步"]
---

# Optimizing Incomplete, Large-Scale and Sparse Multi-Graph Matching in Bioimaging

针对生物成像大规模稀疏多图匹配，提出稀疏置换同步范式与GREEDA，30图问题2分钟求解。

[阅读原文](https://arxiv.org/abs/2406.18215)

## 内容

arXiv:2406.18215v3 Announce Type: replace
Abstract: Multi-graph matching is a fundamental problem in computer vision. Our work is motivated by a challenging application in bioimaging, where dozens or even hundreds of 3D microscopy images of worms must be brought into correspondence. Existing datasets do not cover this large-scale regime, and virtually all existing methods are inapplicable because they assume a complete or dense problem setting. To support further research, our first contribution is a new large-scale dataset based on problem instances from bioimaging. Our second contribution is a comprehensive analysis of the two main multi-graph matching paradigms: direct and permutation synchronization-based formulations. We argue, in part by proof, that practical large-scale methods must explicitly address problem sparsity and incompleteness. Since standard permutation synchronization approaches fail in this setting, we further introduce a sparse permutation synchronization paradigm. Our final contribution is GREEDA, a general method for sparse and incomplete problems that can be instantiated across cost orders and paradigms. While our paper focuses on objective functions up to quadratic order, GREEDA is inherently generalizable to arbitrary orders. On larger, sparse instances, GREEDA outperforms competing methods in both objective value and runtime. For example, for moderately sized problems based on 30 worm images GREEDA produces a high-quality solution within 2 minutes, whereas competitors require at least an hour and yield far worse results. On smaller dense problems, GREEDA remains on par with leading methods while being an order of magnitude faster.
