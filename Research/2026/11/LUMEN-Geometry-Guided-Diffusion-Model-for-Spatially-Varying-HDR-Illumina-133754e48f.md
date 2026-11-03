---
title: "LUMEN: Geometry-Guided Diffusion Model for Spatially-Varying HDR Illumination Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01823"
tags: ["LUMEN", "HDR光照估计", "扩散模型"]
---

# LUMEN: Geometry-Guided Diffusion Model for Spatially-Varying HDR Illumination Estimation

论文提出几何条件扩散框架LUMEN，从单/多视图图像生成任意空间位置HDR环境光照图，并构建700个室内场景数据集。

[阅读原文](https://arxiv.org/abs/2611.01823)

## 内容

arXiv:2611.01823v1 Announce Type: new
Abstract: Estimating scene illumination from images is challenging as lighting is inherently spatially varying, depending on geometry, occlusion, and light sources. Existing methods incorporate geometric cues by deriving local environment maps or probe-based representations, but largely rely on regression or parametric models, resulting in over-smoothed lighting and limited realism. We revisit spatially-varying illumination estimation from a generative perspective and introduce LUMEN, a geometry-conditioned diffusion framework for synthesizing high-dynamic-range (HDR) environment maps at arbitrary spatial locations from single or multi-view images. Specifically, we reconstruct a coarse 3D scene from input images and render partial environment maps at arbitrary locations to encode visibility and spatial structure. These signals are fused with multi-view image features and fed into a diffusion transformer to generate full HDR environment maps. To train the model, we build a synthetic dataset of 700 indoor scenes with dense spatial supervision, including multi-view RGB images, depth, and HDR illumination at multiple sampled locations. This dataset enables the model to learn spatially consistent lighting distributions across diverse scenes. Extensive experiments demonstrate that LUMEN significantly improves visual fidelity and spatial coherence compared to prior approaches.
