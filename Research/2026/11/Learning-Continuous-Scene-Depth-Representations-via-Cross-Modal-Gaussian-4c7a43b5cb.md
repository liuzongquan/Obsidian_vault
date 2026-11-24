---
title: "Learning Continuous Scene Depth Representations via Cross-Modal Gaussian Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28670"
tags: ["深度超分", "高斯渲染", "跨模态"]
---

# Learning Continuous Scene Depth Representations via Cross-Modal Gaussian Rendering

提出跨模态高斯渲染实现任意尺度深度超分，结构感知聚合减少跨边缘混合。

[阅读原文](https://arxiv.org/abs/2611.28670)

## 内容

arXiv:2611.28670v1 Announce Type: new
Abstract: Depth super-resolution with color guidance is a fundamental problem in geometric scene understanding that aims to reconstruct high-resolution depth using structural cues from color images. In practical RGB-D systems, the resolution gap between depth and color images often varies, requiring flexible upsampling factors. However, many existing methods are designed for predefined integer scales. Although implicit methods support arbitrary-scale reconstruction, they typically rely on computationally demanding per-pixel neural decoding and may struggle to recover sharp depth boundaries and fine structures. To this end, we propose a cross-modal Gaussian rendering framework that learns continuous depth representations for arbitrary-scale depth super-resolution. Specifically, we first construct hierarchical Gaussian representations for progressive depth reconstruction, with explicit spatial support defined by learnable Gaussian primitives. Building on this representation, we design a Structure-Aware Gaussian Aggregation module that combines spatial weights with cross-modal feature affinities to reduce aggregation across depth discontinuities. We then develop a Scale-Adaptive Gaussian Rendering module that adapts Gaussian spatial kernels to the target pixel footprint. To further facilitate cross-modal learning, we propose a training strategy that gradually introduces higher-frequency guidance information during training. Extensive experiments on benchmark datasets demonstrate the effectiveness of the proposed method at both in-distribution and out-of-distribution upsampling scales.
