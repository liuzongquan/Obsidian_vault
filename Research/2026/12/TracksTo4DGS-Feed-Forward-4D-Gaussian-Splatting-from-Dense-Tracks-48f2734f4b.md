---
title: "TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00210"
tags: ["TracksTo4DGS", "4D高斯", "前馈渲染"]
---

# TracksTo4DGS: Feed-Forward 4D Gaussian Splatting from Dense Tracks

TracksTo4DGS用冻结的追踪与重建基础模型定义高斯轨迹，只学属性网络，六基准平均PSNR提升3.1dB。

[阅读原文](https://arxiv.org/abs/2612.00210)

## 内容

arXiv:2612.00210v1 Announce Type: new
Abstract: Rendering dynamic scenes from monocular video has attracted growing interest, driven by applications in AR/VR, egocentric perception, and embodied AI. The task is challenging, as it requires jointly recovering accurate geometry, motion, and appearance from a single moving viewpoint. Recently, pretrained foundation models for tracking and reconstruction have made remarkable progress on the first two, providing robust 3D geometry and dense correspondences across diverse environments. However, their outputs are point clouds, which lack the representation needed to render high-quality video. We present TracksTo4DGS, an architecture that closes this gap by decoupling scene geometry and motion from appearance. Rather than learning temporal dynamics from scratch through an ambiguous rendering loss, TracksTo4DGS leverages frozen foundation models to explicitly define the 3D trajectory of each Gaussian, while a dedicated Attribute Network learns only the remaining properties required for high-fidelity rendering. To make dense tracking data computationally tractable, a sparse bottleneck reasons over a compact set of representative trajectories before decoding attributes for the full dense set. By inheriting the robust geometry of these foundation models, TracksTo4DGS achieves strong zero-shot generalization. Trained exclusively with a rendering loss on fixed-length egocentric video, a single model improves average PSNR by 3.1dB over the strongest baseline across six diverse benchmarks, spanning egocentric, handheld, and object-centric captures, and seamlessly generalizes to unseen video lengths without per-dataset tuning.
