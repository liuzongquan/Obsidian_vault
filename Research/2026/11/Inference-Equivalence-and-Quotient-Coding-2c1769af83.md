---
title: "Inference Equivalence and Quotient Coding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21096"
tags: ["推理等价", "商编码", "部分可观测"]
---

# Inference Equivalence and Quotient Coding

定义推理有效性并提出精确推理前沿与商编码，在有限语义声明族下最小化可区分码值数量并分析学习误差。

[阅读原文](https://arxiv.org/abs/2611.21096)

## 内容

arXiv:2611.21096v1 Announce Type: new
Abstract: Incomplete observations can admit multiple physical interpretations without making every task conclusion ambiguous. Recovering all compatible scenes is often unnecessary, whereas indiscriminate compression may change which claims are justified. We ask which distinctions among observation-compatible interpretation sets must be retained to preserve every valid conclusion of a specified task. We first define inference validity as truth across all physically compatible states and characterize it, under a closedness condition, by distances to physically realizable falsifying measurements. For a finite semantic claim family ordered by specificity, the Exact Inference Frontier forms the unique minimal antichain generating all valid claims. We then define inference equivalence between compatibility sets and construct a canonical quotient code from their frontiers. Among deterministic codes admitting exact inference decoding, it induces the coarsest partition, minimizing the number of distinguishable code values rather than storage or computation. Finally, we characterize inference errors from learned compatibility sets, derive conditions for exact inference preservation despite set errors, and evaluate an asymmetric learning surrogate under distribution shifts. On a registered finite bank, 145 compatibility sets yield 31 quotient codes with unchanged valid-claim sets. Across geometry, mechanism, and joint shifts, learned estimates exhibit different accuracy-specificity trade-offs. On 1,962 official HRSID test images, 1,913 distinct candidate sets induce only 36 seven-claim inference signatures, while a visual 3-NN baseline achieves 87.31% precision on issued claims.
