---
title: "MCGI: Manifold-Consistent Graph Indexing for Billion-Scale Disk-Resident Vector Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.01930"
tags: ["MCGI", "向量检索", "局部内在维度"]
---

# MCGI: Manifold-Consistent Graph Indexing for Billion-Scale Disk-Resident Vector Search

用查询自身距离估计LID并按需调整候选列表长度，DiskANN吞吐最高提升1.43倍、十亿级1.24倍。

[阅读原文](https://arxiv.org/abs/2601.01930)

## 内容

arXiv:2601.01930v4 Announce Type: replace-cross
Abstract: Graph-based Approximate Nearest Neighbor (ANN) search often suffers from performance degradation in high-dimensional spaces due to the Euclidean-Geodesic mismatch, where greedy routing diverges from the underlying data manifold. To address this challenge, this paper presents Manifold-Consistent Graph Indexing (MCGI), a geometry-aware and disk-resident indexing method that leverages Local Intrinsic Dimensionality (LID) to allocate the search effort of a graph index according to the intrinsic geometry of data. Specifically, MCGI estimates the LID around each query from the distances that its own search has already computed and resizes the candidate list of the query once, so that queries in high-LID regions receive longer lists while queries in low-LID regions terminate earlier; the estimate itself costs no additional disk reads. Theoretical analysis shows that the success probability of any fixed search list decays exponentially with the LID of the query. At matched high recall, MCGI raises the query throughput of DiskANN on the same standard Vamana index by up to $1.43\times$ on three million-scale benchmarks and by up to $1.24\times$ on the billion-scale SIFT1B and Deep1B.
