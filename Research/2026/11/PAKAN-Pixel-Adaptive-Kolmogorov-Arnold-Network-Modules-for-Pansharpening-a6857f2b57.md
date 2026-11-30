---
title: "PAKAN: Pixel Adaptive Kolmogorov-Arnold Network Modules for Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.15109"
tags: ["PAKAN", "全色锐化", "像素自适应"]
---

# PAKAN: Pixel Adaptive Kolmogorov-Arnold Network Modules for Pansharpening

提出PAKAN像素自适应KAN模块替换固定特征变换，在九个传感器-骨干组合上PSNR均有提升。

[阅读原文](https://arxiv.org/abs/2603.15109)

## 内容

arXiv:2603.15109v2 Announce Type: replace
Abstract: Most pansharpening networks process every location through the same fixed feature transformation: the nonlinearity is learned once and then applied unchanged across edges, textures, and homogeneous regions, even though these regions need different amounts of injected detail. We present PAKAN, two pixel-adaptive Kolmogorov-Arnold network modules that replace this transformation. PAKAN expands features in a fixed spline basis and modulates the learned edge functions with two gates derived from the input, a per-location gate shared over feature channels and a per-channel gate pooled over space, and the two branch responses are multiplied. The same two modules enter two-stream hosts through a fusion interface and single-stream hosts through a refinement interface. On U2Net, PanNet, and FusionNet over WorldView-3, QuickBird, and GaoFen-2, replacing the original unit improves PSNR in all nine sensor-backbone pairs (0.121-1.440 dB) and lowers SAM and ERGAS in all nine, with full-resolution HQNR gains in all nine, at 8.6-13.0% extra parameters and 10.6-12.8% extra FLOPs. A component study shows that the spline response and the input-conditioned gates both contribute: removing either lowers PSNR and raises SAM and ERGAS on every sensor, and the full module is best on all three metrics.
