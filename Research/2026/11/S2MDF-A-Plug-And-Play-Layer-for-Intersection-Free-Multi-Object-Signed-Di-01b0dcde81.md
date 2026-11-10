---
title: "S2MDF: A Plug-And-Play Layer for Intersection-Free Multi-Object Signed Distance Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.29761"
tags: ["S2MDF", "SDF", "无交叠约束"]
---

# S2MDF: A Plug-And-Play Layer for Intersection-Free Multi-Object Signed Distance Fields

提出S2MDF即插即用模块，以硬约束消除多物体SDF相互穿透。

[阅读原文](https://arxiv.org/abs/2605.29761)

## 内容

arXiv:2605.29761v3 Announce Type: replace
Abstract: Compositional implicit surface representations model scenes as collections of objects, each encoded by a Signed Distance Field (SDF). A fundamental limitation of this approach is that multiple SDFs can produce geometries that interpenetrate, violating physical plausibility. Existing mitigation strategies rely on soft penalty terms that reduce but do not eliminate intersections, and require careful loss weighting. To truly prevent interpenetration, we propose a hard constraint on vector-valued SDFs and introduce S2MDF, a lightweight plug-and-play module that enforces the constraint on any object-compositional SDF representation without architectural modifications. It introduces negligible computational overhead and is compatible with linearly-interpolated standard meshing algorithms such as Marching Cubes. It can be applied during training or as a post-processing step. Experiments on multiple state-of-the-art compositional methods show that S2MDF reduces intersections to numerical precision while preserving reconstruction quality, outperforming existing mitigation strategies.
