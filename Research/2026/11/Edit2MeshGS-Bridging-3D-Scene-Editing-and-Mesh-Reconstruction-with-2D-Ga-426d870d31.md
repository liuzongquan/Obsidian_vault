---
title: "Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36186"
tags: ["Edit2MeshGS", "3D场景编辑", "网格重建"]
---

# Edit2MeshGS: Bridging 3D Scene Editing and Mesh Reconstruction with 2D Gaussian Splatting

提出Edit2MeshGS，用2D高斯泼溅联合实现3D场景编辑与网格重建。

[阅读原文](https://arxiv.org/abs/2611.36186)

## 内容

arXiv:2611.36186v1 Announce Type: cross
Abstract: 3D scene editing transforms source scenes into target scenes according to instructions. However, existing Gaussian Splatting-based scene editing methods degrade scene geometry and leave source structures behind, failing to achieve both high-fidelity editing and reliable mesh reconstruction. Therefore, we propose Edit2MeshGS, a framework that achieves both high-fidelity 3D scene editing and reliable mesh reconstruction. The framework uses shared conditioning to guide a diffusion-based editing model toward the intended editing direction, achieving high-fidelity editing. Meanwhile, geometric constraints are introduced during scene optimization to mitigate geometric degradation. Semantic Transition Pruning (STP) is further proposed to model the source-to-target semantic transitions of Gaussians and remove residual source structures, improving Edit2MeshGS's mesh reconstruction quality. Experiments show Edit2MeshGS improves CLIP scores and mesh quality by 41.8% and 74.0%, respectively, compared with the second-best method, demonstrating its effectiveness.
