---
title: "TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05606"
tags: ["TopoRefine", "网格细化", "3D生成"]
---

# TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation

提出几何引导的网格细化框架TopoRefine，在重建连接前联合优化顶点位置与局部顶点数量，在主流网格生成器输出上提升几何精度与连接质量。

[阅读原文](https://arxiv.org/abs/2612.05606)

## 内容

arXiv:2612.05606v1 Announce Type: cross
Abstract: Recent advances in 3D generation have enabled the direct mesh generation with explicit vertices and faces, but their outputs may still lack fine details or contain unintended surface gaps. These defects can stem from misplaced or insufficient local vertices and may persist despite connectivity changes. We introduce TopoRefine, a geometry-guided mesh refinement framework that addresses these errors by jointly refining vertex positions and local vertex counts before reconstructing connectivity. Specifically, we encode the input vertices into a shared latent shape representation, from which local vertex allocation is predicted to guide coordinate reconstruction. This couples the number and placement of reconstructed vertices within a common geometric context, keeping local corrections consistent with the overall shape. A vertex-to-face module then reconstructs mesh faces from the refined vertices, incorporating these geometric corrections into the final mesh. Extensive experiments demonstrate state-of-the-art mesh refinement performance, improving geometric accuracy and connectivity quality on outputs from leading mesh generators.
