---
title: "InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37891"
tags: ["InstanceRecon", "稀疏视图重建", "实例分解"]
---

# InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views

将稀疏多视图场景重建表述为共享坐标系下N个体积的联合生成，按邻近图着色分配实例以保持N小。

[阅读原文](https://arxiv.org/abs/2611.37891)

## 内容

arXiv:2611.37891v1 Announce Type: new
Abstract: We introduce a new approach to instance-decomposed 3D scene reconstruction from sparse multi-view RGB images, producing indoor scenes whose objects are individually complete, editable, and high-fidelity. Rather than reconstructing objects independently and composing them afterward, we formulate scene reconstruction as the joint generation of N volumes in a shared coordinate frame. We distribute instances across volumes via proximity-weighted graph coloring with soft constraints: touching objects are placed in different volumes, and where no valid coloring exists, only the least-close contacts share one. Each volume thus contains a variable number of spatially separated objects, keeping $N$ small and independent of scene complexity, while each object can be extracted as a complete 3D entity. We lift a strong object-level 3D generative prior to this representation and jointly infer object geometry and spatial arrangement with a single scene-level model, guided by per-volume geometry conditioning. This joint formulation improves reconstruction quality over compositional approaches, while the volume-based representation scales to scenes with an arbitrarily large number of objects.
