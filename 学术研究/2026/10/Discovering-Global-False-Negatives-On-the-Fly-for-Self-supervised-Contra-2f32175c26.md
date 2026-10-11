---
title: "Discovering Global False Negatives On the Fly for Self-supervised Contrastive Learning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2502.20612"
tags: ["GloFND", "假负样本", "对比学习"]
---

# Discovering Global False Negatives On the Fly for Self-supervised Contrastive Learning

GloFND在对比学习中在线全局学习每个锚点的假负样本阈值，计算开销与数据集规模无关。

[阅读原文](https://arxiv.org/abs/2502.20612)

## 内容

arXiv:2502.20612v2 Announce Type: cross
Abstract: In self-supervised contrastive learning, negative pairs are typically constructed using an anchor image and a sample drawn from the entire dataset, excluding the anchor. However, this approach can result in the creation of negative pairs with similar semantics, referred to as "false negatives", leading to their embeddings being falsely pushed apart. To address this issue, we introduce GloFND, an optimization-based approach that automatically learns on the fly the threshold for each anchor data to identify its false negatives during training. In contrast to previous methods for false negative discovery, our approach globally detects false negatives across the entire dataset rather than locally within the mini-batch. Moreover, its per-iteration computation cost remains independent of the dataset size. Experimental results on image and image-text data demonstrate the effectiveness of the proposed method. Our implementation is available at https://github.com/vibalcam/GloFND.
