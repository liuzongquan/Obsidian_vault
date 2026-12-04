---
title: "Can We Regress Periods from Differential Representations?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04399"
tags: ["周期估计", "dm-dt表示", "卷积Transformer"]
---

# Can We Regress Periods from Differential Representations?

将周期估计转为dm-dt图像上的空间模式识别，用混合卷积-Transformer直接回归周期，多领域验证。

[阅读原文](https://arxiv.org/abs/2612.04399)

## 内容

arXiv:2612.04399v1 Announce Type: new
Abstract: Periodicity is a recurring structure in natural signals, motion, and video. Yet estimating a period is commonly formulated as a search over candidate values, with the resolution of the estimate determined by the candidate grid. We ask whether a period can instead be inferred directly from the structure of the observations. Our starting observation is that pairs of measurements separated by an integer multiple of the period tend to exhibit similar values. Collecting pairwise time differences and value differences into a two-dimensional dm-dt image makes this repetition visible as a sequence of bands. On a logarithmic time-gap axis, changing the period shifts the bands while preserving their arrangement, turning period estimation into a spatial pattern-recognition problem. We use a hybrid convolutional-transformer architecture to regress the period from this image. Since periods measured from real recordings inherit the errors of the methods used to obtain them, we train on synthetic signals with exact periods, constructed using the shapes, sampling patterns, and noise of real observations. The model outperforms existing methods on synthetic data. Across additional domains, the same representation and network count repeated actions in video, recover stellar periods, assess periodicity in tide-gauge records, and detect circadian rhythms in gene-expression data. Finally, attribution and deletion experiments on synthetic signals show that period prediction relies primarily on the spatial regions corresponding to the expected bands.
