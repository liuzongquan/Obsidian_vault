---
title: "TAP: Tapping the Discriminative Potential of Frozen Representations for Class-Incremental Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25478"
tags: ["TAP", "类增量学习", "冻结CLIP"]
---

# TAP: Tapping the Discriminative Potential of Frozen Representations for Class-Incremental Learning

提出TAP框架，在冻结CLIP嵌入空间以轻量优化累积类别信息，九个数据集上取得SOTA。

[阅读原文](https://arxiv.org/abs/2611.25478)

## 内容

arXiv:2611.25478v1 Announce Type: new
Abstract: Pre-trained models provide transferable representations for class-incremental learning (CIL). However, sequentially adapting these representations introduces optimization costs and may disrupt old-class feature structure. This motivates us to explore whether the discriminative potential of these representations can be further exploited by continually accumulating class information while keeping the encoders frozen. To this end, we propose TAP, a new and novel framework for tapping the discriminative potential of frozen representations in class-incremental learning. It accumulates visual and semantic class information in the frozen CLIP embedding space with only lightweight optimization. TAP comprises three modules: class-conditional visual distribution modeling, class-adaptive semantic calibration, and visual-semantic posterior fusion. The first module retains class means and within-class scatters, combining class-specific and shared covariances to stabilize distribution estimation. The second module learns class-specific weights over text templates from current-task images, adapting text representations to downstream classes. The third module combines the visual and semantic posteriors through a weighted product of experts for prediction over all seen classes without retaining images from previous tasks. Across nine datasets under two incremental protocols, TAP achieves state-of-the-art performance, attaining the highest average incremental and final-stage accuracies among the compared methods. The code is provided as an ancillary file.
