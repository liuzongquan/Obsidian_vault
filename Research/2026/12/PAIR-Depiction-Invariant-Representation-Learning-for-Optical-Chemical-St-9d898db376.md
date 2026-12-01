---
title: "PAIR: Depiction-Invariant Representation Learning for Optical Chemical Structure Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40395"
tags: ["PAIR", "化学结构识别", "对比学习"]
---

# PAIR: Depiction-Invariant Representation Learning for Optical Chemical Structure Recognition

提出描绘不变表示学习框架PAIR，PAIR-2B平均精确分子准确率85.92%，Markush任务领先10点。

[阅读原文](https://arxiv.org/abs/2611.40395)

## 内容

arXiv:2611.40395v1 Announce Type: new
Abstract: Optical chemical structure recognition (OCSR) must recover the same molecular structure from drawings that vary widely in style, layout, and image quality. Several leading methods address this task through explicit atom and bond prediction, supervising the structure recovered from each image. We explore a complementary form of structural supervision: encouraging representations of different depictions of the same molecule to agree, so that recognition depends less on appearance and more on shared molecular identity. We propose Paired-view Alignment for Invariant Recognition (PAIR), a framework that learns representations insensitive to variations in molecular depiction while preserving distinctions between chemical structures. PAIR achieves this through shared learnable queries and cross-view contrastive learning on paired real and rendered molecular images. To complement the query-based representations, residual fusion preserves fine-grained spatial evidence for accurate SMILES decoding. Evaluated on six OCSR benchmarks with three diverse backbones, PAIR consistently improves recognition performance, with PAIR-2B achieving a mean exact molecular accuracy of 85.92\%. Specifically, on the task of Markush structure recognition, PAIR-2B surpasses the current state-of-the-art OCSR model by 10 percentage points. Further analyses demonstrate improved cross-view alignment and retrieval, while ablation studies support the contributions of the proposed components. These results confirm that learning depiction invariance provides effective structural supervision that complements molecular reconstruction for robust OCSR.
