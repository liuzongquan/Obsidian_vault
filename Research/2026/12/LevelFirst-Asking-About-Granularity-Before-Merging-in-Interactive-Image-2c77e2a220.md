---
title: "LevelFirst: Asking About Granularity Before Merging in Interactive Image Clustering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38429"
tags: ["LevelFirst", "交互式聚类", "粒度选择"]
---

# LevelFirst: Asking About Granularity Before Merging in Interactive Image Clustering

交互式图像聚类先询问用户粒度再询问合并，粗粒度目标ARI由66.5提升至78.4。

[阅读原文](https://arxiv.org/abs/2611.38429)

## 内容

arXiv:2611.38429v1 Announce Type: new
Abstract: An image collection can support several valid partitions. The same CIFAR-100 images, for example, can be grouped into 100 fine classes or 20 superclasses. LevelFirst asks about the user's intended granularity before asking which groups to merge. A vision-language model proposes a two-level naming hierarchy for graph communities obtained without a target cluster count. The user decides whether to group or separate the specific names under each of the three general names that cover the most images. Each queried branch keeps its own answer, and the majority sets the default for unqueried branches. Seven pairwise merge queries follow, and a final cleaning step trains a metric-learning head on pseudo-labels supported by zero-shot name predictions and neighbor agreement. We evaluate 26 benchmark settings using label-derived simulated feedback. Before cleaning, LevelFirst achieves a mean adjusted Rand index (ARI, scaled by 100) of 75.4 with ten answers, compared with 72.9 for ten pairwise merge queries. The gain is concentrated on coarse targets (78.4 vs. 66.5), and the scores are close on fine targets (74.5 vs. 74.8). After cleaning, LevelFirst reaches 77.6, compared with 74.5 for calibrated merging with a language-model judge and the same cleaning. With independent answer flips at probability 0.2, improvements on coarse targets yield a 4.6-point overall mean gain before cleaning over the zero-answer partition based on specific names. At a flip probability of 0.1, LevelFirst misses its prespecified degradation threshold.
