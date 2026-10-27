---
title: "Vision Token Pruning via Query-Vision Interaction Decomposition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33215"
tags: ["QViD", "视觉token剪枝", "低秩交互"]
---

# Vision Token Pruning via Query-Vision Interaction Decomposition

利用查询-视觉交互矩阵的低秩结构做免训练视觉token剪枝，强压缩下增益最明显。

[阅读原文](https://arxiv.org/abs/2610.33215)

## 内容

arXiv:2610.33215v1 Announce Type: cross
Abstract: Large vision-language models (VLMs), which process both visual inputs and text queries, incur high inference costs due to the large number of visual tokens, making visual token pruning a natural approach for improving efficiency. Recent work has leveraged query information to guide token selection, often through heuristics derived from attention patterns or token dynamics. However, these approaches do not explicitly exploit the underlying structure of query-vision interactions. We address this gap by observing that the query-vision interaction matrix, naturally induced by the query and key projections already present in transformer attention, is effectively low-rank, with a small number of dominant latent interaction modes capturing query-relevant semantics. Motivated by this observation, we propose Query-Vision Decomposition (QViD), a novel training-free query-aware visual token pruning method that exploits this structure. Extensive experiments on both image and video understanding benchmarks show that QViD consistently improves performance under matched token budgets, with the largest gains appearing under aggressive compression regimes.
