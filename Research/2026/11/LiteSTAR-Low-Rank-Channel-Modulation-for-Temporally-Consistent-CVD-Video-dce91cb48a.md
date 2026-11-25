---
title: "LiteSTAR: Low-Rank Channel Modulation for Temporally Consistent CVD Video Compensation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32140"
tags: ["LiteSTAR", "色觉障碍", "视频重着色"]
---

# LiteSTAR: Low-Rank Channel Modulation for Temporally Consistent CVD Video Compensation

LiteSTAR用低秩通道调制实现时序一致的色觉障碍视频重着色，仅0.05M参数。

[阅读原文](https://arxiv.org/abs/2611.32140)

## 内容

arXiv:2611.32140v1 Announce Type: new
Abstract: Color Vision Deficiency (CVD) affects a large population worldwide, yet practical recoloring must run continuously on-device. Frame-wise video recoloring produces color flickering, while existing methods rely on costly cross-frame alignment in pixel or feature space. We observe that color flickering correlates with variations in channel-wise responses, with color-sensitive variations concentrated in a low-rank subspace. Based on this observation, we propose Lightweight Spatio-Temporal Adaptive Recoloring (LiteSTAR), built around LiCaD, a plug-and-play Lightweight Channel-Adaptive Decoder. LiCaD performs temporal filtering in a low-rank state space with learned process and observation uncertainties. It then modulates feature channels to achieve temporal consistency without explicit spatial alignment. LiteSTAR further employs adaptive patch routing to improve color discrimination for CVD users while avoiding unnecessary over-enhancement. We also introduce EgoCVDSet, the first egocentric video benchmark for CVD recoloring. Extensive quantitative and qualitative experiments demonstrate that LiteSTAR achieves superior performance with only 0.05M parameters. LiCaD further demonstrates strong generalization across different tasks and network architectures. The code, models, and dataset will be released after review.
