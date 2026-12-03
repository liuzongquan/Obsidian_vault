---
title: "OrthoSLAM: Aerial Localization and Mapping without a Surface Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04261"
tags: ["OrthoSLAM", "航空定位", "正射影像"]
---

# OrthoSLAM: Aerial Localization and Mapping without a Surface Model

OrthoSLAM无需数字表面模型，用正射影像加滑窗BA联合估计位姿与地标高度，实现近米级定位。

[阅读原文](https://arxiv.org/abs/2612.04261)

## 内容

arXiv:2612.04261v1 Announce Type: new
Abstract: Accurate six-degree-of-freedom localization is essential for unmanned aerial vehicle navigation when satellite positioning is unreliable. Prior work has addressed this problem by matching live images against geographically referenced orthophotos. Co-registered digital surface models (DSMs) provide height-aligned 3D anchor positions that enable perspective-n-point camera localization. Misaligned, coarse, inaccurate, or out-of-date DSM data can corrupt this camera localization. We propose OrthoBA, a sliding-window bundle adjustment estimator that jointly estimates georeferenced camera poses and landmark heights without a DSM. We examine weak tilt constraints on flat ground and show how inertial and relative altitude measurements can constrain both orientation and vertical drift. We then build OrthoSLAM on top of this back end and sensor constraints to enable online localization and sparse mapping, using the orthophoto as the sole reference map. With an approximate initial pose, the system achieves near-meter horizontal accuracy and higher joint pose recall than all baselines without a DSM input across 10 synthetic and 26 real flights. With OrthoSLAM, we extend aerial localization and sparse mapping to areas without a high-resolution surface model.
