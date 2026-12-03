---
title: "CoLSI: A benchmark for cooperative UAV landing perception and surface tilt estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02653"
tags: ["CoLSI", "无人机着陆", "倾斜估计"]
---

# CoLSI: A benchmark for cooperative UAV landing perception and surface tilt estimation

论文提出协作无人机着陆感知基准CoLSI，含15,400张仿真图与8,093张实拍图，CoLSI-Net取得83.26%的F1@5°与3.39°的MAE90。

[阅读原文](https://arxiv.org/abs/2612.02653)

## 内容

arXiv:2612.02653v1 Announce Type: new
Abstract: Cooperative unmanned aerial vehicle (UAV) landing requires identifying target markers and measuring the tilt of their supporting surfaces. Perspective and camera pose create ambiguity between appearance and physical slope, while inclined contact introduces risks of sliding, overturning, and rotor strikes. We introduce CoLSI, the first benchmark for jointly perceiving the class, complete visible region, and gravity-referenced tilt of multiclass cooperative markers with unknown instance-specific geometric templates. Given a single RGB image, camera intrinsics, and reliable gravity, the task outputs marker classes, visible masks, surface tilt, and slope levels. The CoLSI dataset contains 15,400 simulated images with semantic and geometric ground truth for quantitative evaluation and 8,093 real images of markers and calibration scenes. F1@5{\deg} and failure-penalized mean absolute error (MAE90) integrate region matching, classification, angular error, and object failures. We propose CoLSI-Net, which uses Cycle-consistent Feature Alignment (CFA) for shallow-to-deep correspondence and Quality-Semantic Fusion (QSF) for dynamic support. Consistency-guided Cross-scale Support Attention (CCSA) couples correspondence context with candidate priors. The network connects to frozen MoGe-3, ConvNeXt-Tiny, and a residual multilayer perceptron (MLP) to form a complete tilt-perception baseline. On the CoLSI dataset, foreground mean intersection over union (mIoU), joint F1@5{\deg}, and MAE90 reach 98.72%, 83.26%, and 3.39{\deg}, respectively. CoLSI connects cooperative marker recognition with landing-surface measurement, providing dedicated data, a baseline, and evaluation protocols for slope-aware perception.
