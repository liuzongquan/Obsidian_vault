---
title: "A Gaussian Primitive Data Management Framework for Efficient 3DGS Trajectory Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20546"
tags: ["GDM-GS", "3DGS", "轨迹渲染"]
---

# A Gaussian Primitive Data Management Framework for Efficient 3DGS Trajectory Rendering

将3DGS轨迹渲染视为空间数据管理问题，用视锥范围查询与跨视图共享物化及CPU-GPU混合流水线降低延迟。

[阅读原文](https://arxiv.org/abs/2611.20546)

## 内容

arXiv:2611.20546v1 Announce Type: cross
Abstract: Trajectory rendering, which renders novel views of a reconstructed 3D scene along a camera path, is a core operation in digital twins and autonomous inspection. Structured 3D Gaussian Splatting (3DGS) renders a single view in real time by decoding sparse anchors into Gaussians on demand, but it renders a trajectory view by view: every view projects all anchors to select them, re-decodes anchors already requested by neighboring views, and runs all steps on the GPU while the CPU idles. We treat this as a spatial data management problem, where anchors are spatial objects, views are range queries, and decoded Gaussians are shared derived data, and propose GDM-GS, which removes redundancy at three levels. Within a view, an anchor index and an occluder index answer each view as a holed-frustum range query, so out-of-view and provably hidden anchors are never decoded. Across views, shared materialization decodes each requested anchor once per group of consecutive views while preserving each view's selection. Across processors, a hybrid pipeline balances selections between the CPU and the GPU before grouped decoding under bounded memory. Experiments on large-scale public scenes show that GDM-GS substantially reduces trajectory rendering latency while preserving image quality.
