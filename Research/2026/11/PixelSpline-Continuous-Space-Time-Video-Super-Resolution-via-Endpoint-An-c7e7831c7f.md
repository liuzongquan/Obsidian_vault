---
title: "PixelSpline: Continuous Space-Time Video Super-Resolution via Endpoint-Anchored Shared Pixel Trajectories"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06870"
tags: ["PixelSpline", "视频超分", "时空超分"]
---

# PixelSpline: Continuous Space-Time Video Super-Resolution via Endpoint-Anchored Shared Pixel Trajectories

提出连续时空视频超分框架，用端点锚定的共享像素轨迹提升运动一致性与质量效率权衡。

[阅读原文](https://arxiv.org/abs/2611.06870)

## 内容

arXiv:2611.06870v1 Announce Type: new
Abstract: Existing continuous space-time video super-resolution methods often infer motion from only two endpoint frames and model the two motion directions independently, making them vulnerable to ambiguous correspondence and inconsistent trajectories. We introduce a continuous STVSR framework that combines long-context encoding, continuous HR feature lifting, and an endpoint-anchored PixelSpline. Long-range observations provide more reliable endpoint representations, while continuous upsampling constructs detailed appearance features directly on the requested HR grid. PixelSpline explicitly models each pixel's motion as a single continuous trajectory shared by both endpoints. Using this trajectory, our method warps endpoint colors into a coarse intermediate frame and aligns the HR features for residual reconstruction. Experiments across spatial and temporal upsampling settings demonstrate that the proposed framework offers a favorable quality--efficiency trade-off.
