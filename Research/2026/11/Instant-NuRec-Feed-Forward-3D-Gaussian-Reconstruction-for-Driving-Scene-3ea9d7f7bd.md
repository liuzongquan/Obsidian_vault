---
title: "Instant NuRec: Feed-Forward 3D Gaussian Reconstruction for Driving Scene Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14203"
tags: ["Instant NuRec", "3D高斯", "自动驾驶仿真"]
---

# Instant NuRec: Feed-Forward 3D Gaussian Reconstruction for Driving Scene Simulation

提出前馈3DGS重建模型，约1.5秒重建多相机驾驶场景，Waymo上PSNR超最强基线2.01dB。

[阅读原文](https://arxiv.org/abs/2607.14203)

## 内容

arXiv:2607.14203v3 Announce Type: replace-cross
Abstract: 3D simulation platforms are critical for autonomous driving because they enable end-to-end policy evaluation, thereby reducing development costs and improving safety. In recent years, neural simulation has become predominant, with methods such as NuRec playing a central role; however, these methods remain relatively slow and typically require per-scene tuning. In this work, we present Instant NuRec, a feed-forward neural reconstruction model that turns a short multi-view driving log into a fully simulatable 3D Gaussian Splatting (3DGS) world in a single forward pass. The model accepts multi-view input from a calibrated camera rig and emits a layered output consisting of static and dynamic 3DGS layers, a sky cubemap, and per-camera ISP corrections, while providing native support for non-pinhole camera models via 3DGUT. It reconstructs a 10-20-second multi-camera scene in roughly 1.5 seconds and achieves a PSNR on the Waymo Open Dataset that is 2.01 dB above the strongest evaluated baseline. Instant NuRec is deeply integrated into NuRec and is compatible with AlpaSim for closed-loop simulation.
