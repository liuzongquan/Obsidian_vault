---
title: "SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05374"
tags: ["SemCDCL", "语义回跳", "冲突集"]
---

# SemCDCL: Conflict-Driven Semantic Backjumping for Efficient Language Model Reasoning

把推理视为依赖感知搜索，验证失败时提取最小冲突集并语义回跳，决策扩展最多降3.12倍。

[阅读原文](https://arxiv.org/abs/2612.05374)

## 内容

arXiv:2612.05374v1 Announce Type: new
Abstract: Test-time reasoning methods usually repair a failed language-model trace by restarting, resampling its last step, or expanding a search tree. These strategies discard a useful signal: a verifier's failure often implicates a small, non-local subset of earlier decisions. We introduce SemCDCL, a model-agnostic inference algorithm that treats reasoning as dependency-aware search. Each generated step declares the prior claims on which it depends. When verification fails, SemCDCL extracts a minimized conflict set, learns a nogood that blocks semantically equivalent combinations of claims, and backjumps to the most recent implicated decision. Conservative semantic matching makes nogoods reusable without assuming exact string identity. We give sufficient conditions for safe pruning and completeness relative to a finite abstract search space. In a controlled study with matched proposal order, SemCDCL reduces decision expansions by up to 3.12$\times$ over chronological repair, and the gain grows with dependency span. On four reasoning benchmarks, where all methods traverse the same candidate lattice, SemCDCL reaches 63.8% mean accuracy with 14.8% fewer generated tokens than chronological repair (63.4%), while keeping unsafe pruning below 1%. These results suggest that verifier feedback should be used not only to score traces, but also to learn which combinations of decisions must not be revisited.
