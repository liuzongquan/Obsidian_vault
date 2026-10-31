---
title: "MeshSuite: A Unified Benchmark for Triangle- and Mesh-Based Neural Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01306"
tags: ["MeshSuite", "神经渲染", "引擎部署"]
---

# MeshSuite: A Unified Benchmark for Triangle- and Mesh-Based Neural Rendering

提出MeshSuite基准，评估三角或网格神经渲染在图形引擎部署与非引擎渲染下的质量与完整性。

[阅读原文](https://arxiv.org/abs/2609.01306)

## 内容

arXiv:2609.01306v5 Announce Type: replace-cross
Abstract: Triangle- and mesh-based neural rendering seeks to bridge neural representations and graphics engines through triangle primitives compatible with standard rasterization. Yet existing methods were developed and evaluated under inconsistent settings, with few direct comparisons and little evaluation in graphics engines. We introduce MeshSuite, the first benchmark for systematic evaluation of engine deployment and Non-Engine Render in triangle- and mesh-based neural rendering. MeshSuite evaluates two deployment settings: Standard Deployment, using an opaque mesh pipeline with vertex colors and hardware Z-buffering; and Dedicated Deployment, using method-specific engine implementations to preserve appearance and compositing features. For mesh splatting, we also audit exported surfaces for topological and geometric integrity as downstream graphics assets. Our results show that engine deployment reduces image quality in both settings; among evaluated methods, MeshSplatting degrades least under Standard Deployment. Dedicated Deployment preserves most fidelity at roughly 5-33x the runtime of Standard Deployment across two deployment datasets. For mesh splatting, explicit connectivity and shared indexing remain limited: shared vertex indexing alone guarantees neither manifoldness nor global connectivity. These findings show that rasterizability is only part of graphics readiness and underscore the need to assess engine deployment. Project page: https://x-up-lab.github.io/research/meshsuite.
