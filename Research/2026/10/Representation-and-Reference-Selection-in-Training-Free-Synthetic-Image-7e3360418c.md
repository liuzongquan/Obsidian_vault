---
title: "Representation and Reference Selection in Training-Free Synthetic Image Attribution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.12052"
tags: ["图像溯源", "CLIP", "DINOv2"]
---

# Representation and Reference Selection in Training-Free Synthetic Image Attribution

分析免训练合成图像溯源中表征层与参考集构建的交互，发现中间层表征溯源准确率最高。

[阅读原文](https://arxiv.org/abs/2607.12052)

## 内容

arXiv:2607.12052v2 Announce Type: replace-cross
Abstract: Synthetic image attribution aims at identifying the generator responsible for a given AI-generated image. Training-free reference-based attribution methods are easily scalable, since newly emerging generators can be incorporated by adding source-specific references rather than retraining a task-specific classifier. Their performance depends on two coupled factors: the representation space used for comparison and the way source-specific references are constructed. However, the interaction between these two factors remains largely unexplored. In this paper, we provide a controlled analysis of this interaction using references and off-the-shelf pretrained representations. We study representations extracted from different layers of CLIP and DINOv2, along with three reference selection strategies with varying semantic constraints: arbitrary, semantically aligned, and resynthesis-based references. Our results show that attribution accuracy generally peaks at intermediate representation levels, indicating that source-discriminative cues are more accessible before strong semantic abstraction dominates. We further show that intermediate representations are not completely semantically neutral, making reference selection critical: semantically constrained references reduce query-reference mismatch and improve attribution, especially under limited reference budgets. Resynthesis is useful in low-reference regimes, while semantically aligned references provide a better accuracy-cost trade-off when a moderate-sized reference pool is available. Our findings show that training-free reference-based attribution should be understood as the interaction between where images are compared, how the reference set is constructed, and how many references are available. Code and datasets are available at https://github.com/meiling-fdu/RefPrint.
