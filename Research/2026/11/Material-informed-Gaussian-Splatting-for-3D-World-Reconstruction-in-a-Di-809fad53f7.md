---
title: "Material-informed Gaussian Splatting for 3D World Reconstruction in a Digital Twin"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.20348"
tags: ["高斯泼溅", "数字孪生", "材质重建"]
---

# Material-informed Gaussian Splatting for 3D World Reconstruction in a Digital Twin

提出仅用相机的3D高斯泼溅流程，结合语义材质掩码重建数字孪生场景并分配物理材质。

[阅读原文](https://arxiv.org/abs/2511.20348)

## 内容

arXiv:2511.20348v4 Announce Type: replace
Abstract: 3D reconstruction for Digital Twins often relies on LiDAR-based methods, which provide accurate geometry but lack the semantics and textures naturally captured by cameras. Traditional LiDAR-camera fusion approaches require complex calibration and still struggle with certain materials like glass, which are visible in images but poorly represented in point clouds. We propose a camera-only pipeline that reconstructs scenes using 3D Gaussian Splatting from multi-view images, extracts semantic material masks via vision models, converts Gaussian representations to mesh surfaces with projected material labels, and assigns physics-based material properties for accurate sensor simulation in modern graphics engines and simulators. This approach combines photorealistic reconstruction with physics-based material assignment, providing sensor simulation fidelity comparable to LiDAR-camera fusion while eliminating hardware complexity and calibration requirements. We validate our camera-only method using an internal dataset from an instrumented test vehicle, leveraging LiDAR as ground truth for reflectivity validation alongside image similarity metrics.
