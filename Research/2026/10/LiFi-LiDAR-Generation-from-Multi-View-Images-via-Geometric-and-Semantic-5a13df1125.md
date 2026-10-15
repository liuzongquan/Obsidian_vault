---
title: "LiFi: LiDAR Generation from Multi-View Images via Geometric and Semantic Collaborative Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19786"
tags: ["LiDAR生成", "多视图", "LiFi"]
---

# LiFi: LiDAR Generation from Multi-View Images via Geometric and Semantic Collaborative Guidance

提出LiFi从多视图图像生成LiDAR，用几何和语义双分支引导扩散，性能超SOTA。

[阅读原文](https://arxiv.org/abs/2610.19786)

## 内容

arXiv:2610.19786v1 Announce Type: new
Abstract: Generating LiDAR point clouds from multi-view camera images is a valuable task with applications in controllable data synthesis, cross-modal simulation and various perception tasks. However, most existing methods are not specifically designed for this task, and the quality of their generated LiDAR remains limited. Moreover, these methods typically focus only on semantic cues in images or generate LiDAR from a monocular camera image. In this work, we introduce LiFi (LiDAR From images), a dedicated framework for generating visually and geometrically aligned LiDAR scenes from multi-view camera images. LiFi guides the latent diffusion process through two complementary branches: geometry and semantics. The geometry branch constructs scene features from images through a reverse sampling algorithm and an uncertainty-aware geometric encoder combined with DepthAnything3, whereas the semantic branch provides high-level semantic representations via a cross-view interaction module. We further introduce a dual-branch balanced classifier-free guidance (CFG) strategy, which enhances the model's conditional generation capability while preserving the independent learning and collaborative controllability of the two branches. Extensive experiments demonstrate that LiFi outperforms state-of-the-art methods in generating high-fidelity LiDAR scenes. The code will be publicly available at: https://github.com/szzhou88/LiFi.
