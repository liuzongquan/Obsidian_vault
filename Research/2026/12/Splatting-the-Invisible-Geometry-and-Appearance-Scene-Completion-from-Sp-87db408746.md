---
title: "Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00753"
tags: ["InvisiSplat", "稀疏视角", "场景补全"]
---

# Splatting the Invisible: Geometry and Appearance Scene Completion from Sparse Views

InvisiSplat在3D中直接完成几何与外观补全，用高斯泼溅VAE与两步流模型从稀疏视角重建被遮挡区域。

[阅读原文](https://arxiv.org/abs/2612.00753)

## 内容

arXiv:2612.00753v1 Announce Type: new
Abstract: Novel view synthesis methods such as 3D Gaussian Splatting degrade under sparse-view settings, suffering from an inability to extrapolate beyond observed regions. To enable high fidelity reconstruction and rendering from sparse views, inpainting of sparsely observed areas and completion of occluded regions is required. Unlike existing approaches that perform these tasks using 2D inpainting diffusion models or geometric-only 3D completion models, we propose a fully 3D scene completion framework, called InvisiSplat, that performs geometry and appearance completion directly in 3D. Our method consists of a Gaussian Splat VAE which learns a sparse point cloud latent space that predicts Gaussian Splat parameters from the latents, as well as a two-step flow model that learns to generate samples conditioned on the point cloud latents, different from other approaches that use tokens without 3D coordinates. Our flow model utilizes alternating local 3D attention and global attention, balancing the need for precise local geometry and large-scale spatial context. Across several indoor datasets, we demonstrate that our method produces $33\% - 93\%$ higher fidelity 3D geometry over prior work while attaining competitive performance on appearance metrics when compared to existing approaches.
