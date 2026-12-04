---
title: "Parallax: Streaming Polyp Segmentation via Spatial and Temporal References"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04845"
tags: ["息肉分割", "流式分割", "SUN-SEG-Hard"]
---

# Parallax: Streaming Polyp Segmentation via Spatial and Temporal References

Parallax用空间与时间参考实现流式视频息肉分割，SUN-SEG-Hard Dice 88.06%，吞吐约为STDDNet两倍。

[阅读原文](https://arxiv.org/abs/2612.04845)

## 内容

arXiv:2612.04845v1 Announce Type: new
Abstract: Online video polyp segmentation is challenging because polyps often exhibit subtle appearance differences from surrounding mucosa, and these differences must be tracked across frames despite camera motion and illumination changes. Existing methods typically strengthen frame-wise features or aggregate temporal context, but do not explicitly connect local appearance contrast with its persistence over time. Rather than designing intricate feature extractors or complex temporal aggregators, we formulate online video polyp segmentation directly around these two comparisons. We present Parallax, a streaming segmentation framework built on a Spatial Reference and a Temporal Reference. Within each frame, the Spatial Reference estimates a feature distribution from predicted contextual regions and represents each location by its standardized deviation from this distribution. Across frames, the Temporal Reference transports a fixed-size matrix state via local correspondences and updates it through a Protected Delta rule, which projects queries, keys, and erase directions onto the subspace orthogonal to the reference direction, reducing interference from dominant contextual responses and preserving discriminative cues in memory. Notably, even the single-frame baseline equipped only with the Spatial Reference outperforms previous video polyp segmentation methods that exploit temporal context. With both references, Parallax achieves 88.06% Dice on challenging SUN-SEG-Hard subset, while running at 85.5 images/s, approximately 2$\times$ the throughput of STDDNet and 4$\times$ that of SALI, with constant memory overhead independent of video length.
