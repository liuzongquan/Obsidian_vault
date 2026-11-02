---
title: "VoxLution: Evolving Voxels for High-Fidelity 3D Scene Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41501"
tags: ["VoxLution", "3D场景生成", "稀疏体素"]
---

# VoxLution: Evolving Voxels for High-Fidelity 3D Scene Generation

提出VoxLution由粗到细生成高分辨率室内3D场景，在3D-FRONT和ScanNet++降低FPD与FID。

[阅读原文](https://arxiv.org/abs/2610.41501)

## 内容

arXiv:2610.41501v1 Announce Type: new
Abstract: High-resolution 3D indoor scene generation is crucial for immersive applications such as virtual reality, spatial computing, and robotics simulation. We introduce VoxLution, a coarse-to-fine transformer-based approach that generates high-fidelity indoor scenes with rich details, overcoming the overly smooth geometry typical of existing generative models. First, we generate a low-resolution spatial layout; then, based on this structural information, we progressively refine the scene geometry locally in chunks. Key to our approach is formulating 3D super-resolution as a sequence modeling problem over multi-resolution sparse voxel grids. To achieve this, we introduce a training-free, resolution-invariant tokenization scheme that compactly encodes the geometric information of eight octants into a single decimal number. We formulate the transformer sequence to include multiple resolutions, allowing the coarse layout to guide the generation of fine local details. To ensure coherence across local chunks, we incorporate adjacent chunk boundary information directly into the transformer sequencing. VoxLution achieves scene generation at a finer voxel resolution than existing baselines, demonstrating state-of-the-art performance on standard benchmarks with 59.6% lower FPD and 51.1% lower FID on 3D-FRONT, and 70.5% lower FPD and 73.8% lower FID on Scannet++.
