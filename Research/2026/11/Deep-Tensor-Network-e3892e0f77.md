---
title: "Deep Tensor Network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2311.11091"
tags: ["DTN", "张量注意力", "序列算子"]
---

# Deep Tensor Network

Deep Tensor Network用Q、K、V的Gram收缩构造序列算子，无需显式形成n×n矩阵即可精确计算。

[阅读原文](https://arxiv.org/abs/2311.11091)

## 内容

arXiv:2311.11091v4 Announce Type: replace-cross
Abstract: The Deep Tensor Network is a family of sequence operators built from contractions of queries, keys, and values. Tensor Attention mixes tokens through the Gram operators $Q(K^\top K)Q^\top$ and $K(Q^\top Q)K^\top$; Tensor Interaction mixes channels through operators derived from $C=Q^\top K$. Associativity lets us evaluate these products exactly without forming $n\times n$ token matrices. For query/key width $d$ and value width $d\_v$, the Gram constructions use $O(d^2+dd\_v)$ work and summary state per causal token, or $O(d^2)$ when $d\_v=O(d)$. We derive prefix recurrences and distinguish trace, diagonal, and row normalization, including the conditions under which the weights are nonnegative and row-stochastic. The unmasked token operators are positive semidefinite with rank at most $d$, but their entries can be negative. We also give exact evaluations and costs for Hadamard and matrix-exponential variants.
