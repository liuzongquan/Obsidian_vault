---
title: "OctreeSplat: Hierarchical Octree-Guided Feed-Forward Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02658"
tags: ["VoxelTTO", "3DGS", "前馈重建"]
---

# OctreeSplat: Hierarchical Octree-Guided Feed-Forward Gaussian Splatting

VoxelTTO从体素特征解码高斯并引入测试时LoRA优化，提升新视角合成与位姿对齐。

[阅读原文](https://arxiv.org/abs/2611.02658)

## 内容

arXiv:2611.02658v2 Announce Type: replace
Abstract: Recent feed-forward 3D Gaussian Splatting (3DGS) methods typically regress pixel-aligned Gaussian primitives, often causing excessive overlap and artifacts, while inaccuracies in predicted camera poses can lead to misalignment in novel-view synthesis (NVS). We present VoxelTTO, a feed-forward framework for reconstructing geometrically accurate 3DGS from an arbitrary number of images and optional camera parameters. VoxelTTO aggregates dense image features into global voxels and decodes Gaussians from voxel features, breaking the pixel-to-Gaussian correspondence. To exploit known camera parameters while keeping the pretrained visual foundation model (VFM) parameters frozen, we introduce test-time optimization (TTO) that adapts lightweight LoRA modules using pose supervision. We further replace vanilla 3DGS rasterization with stochastic solid volume rendering during training and inference, improving geometric fidelity. Training updates only the voxel-aligned Gaussian reconstruction modules, requiring 80 GPU hours. Experiments on Replica, Tanks and Temples, RE10K, and DTU demonstrate improved RGB-D NVS and camera-pose alignment relative to prior methods.
