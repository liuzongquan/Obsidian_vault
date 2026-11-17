---
title: "CALE: Color-Adaptive Low-Light Enhancement via Learnable Intensity Coordinates"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.21847"
tags: ["CALE", "低光增强", "Box-Cox"]
---

# CALE: Color-Adaptive Low-Light Enhancement via Learnable Intensity Coordinates

提出CALE，用图像自适应Box-Cox强度映射结合结构条件整流流做低光增强。

[阅读原文](https://arxiv.org/abs/2608.21847)

## 内容

arXiv:2608.21847v2 Announce Type: replace
Abstract: Small brightness differences in dark regions are difficult to recover, and their spacing in the coordinates used for restoration depends on the intensity mapping. A globally learned Box--Cox exponent controls the full response, coupling different brightness intervals and applying the same mapping to every image. We propose Color-Adaptive Low-Light Enhancement (CALE), which combines an image-conditioned intensity representation with structure-conditioned rectified flow (\mbox{SR-RF}). The representation, Box--Cox Intensity Adaptation (BIA), refines a normalized Box--Cox transform using a monotone piecewise-linear curve. Compact statistics of the low-light observation determine the output widths of brightness intervals, allowing the response to vary across images. Positive, normalized slopes preserve intensity order and endpoints and give the intensity mapping an analytic inverse. Combined with polar chromaticity, BIA defines the coordinates for the \mbox{SR-RF} network. The mapping and restoration network are trained jointly so that the reconstruction objective shapes the intensity response. Experiments on paired benchmarks and unseen datasets show competitive restoration performance across diverse low-light scenes, with qualitative comparisons illustrating the recovery of scene colors, contrast, and detail. Coordinate ablations separate the effects of interval flexibility and input conditioning, while Full and Tiny models offer quality--computation trade-offs.
