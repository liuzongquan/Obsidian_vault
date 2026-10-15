---
title: "MeshSplatBench: A Unified Benchmark for Triangle- and Mesh-Based Neural Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01306"
tags: ["MeshSuite", "神经渲染", "网格泼溅"]
---

# MeshSplatBench: A Unified Benchmark for Triangle- and Mesh-Based Neural Rendering

论文发布MeshSuite基准，系统评估三角与网格神经渲染在图形引擎中的部署质量，发现引擎部署会降低图像质量且网格连通性仍受限。

[阅读原文](https://arxiv.org/abs/2609.01306)

## 内容

arXiv:2609.01306v3 Announce Type: replace-cross
Abstract: Triangle- and mesh-based neural rendering seeks to bridge neural representations and graphics engines through triangle primitives compatible with standard rasterization. Yet existing methods were developed and evaluated under inconsistent settings, with few direct comparisons and little evaluation in graphics engines. We introduce MeshSuite, the first benchmark for systematic evaluation of engine deployment and Non-Engine Render in triangle- and mesh-based neural rendering. MeshSuite evaluates two deployment settings: Standard Deployment, using an opaque mesh pipeline with vertex colors and hardware Z-buffering; and Dedicated Deployment, using method-specific engine implementations to preserve appearance and compositing features. For mesh splatting, we also audit exported surfaces for topological and geometric integrity as downstream graphics assets. Our results show that engine deployment reduces image quality in both settings; among evaluated methods, MeshSplatting degrades least under Standard Deployment. Dedicated Deployment preserves most fidelity at roughly 5-33x the runtime of Standard Deployment across two deployment datasets. For mesh splatting, explicit connectivity and shared indexing remain limited: shared vertex indexing alone guarantees neither manifoldness nor global connectivity. These findings show that rasterizability is only part of graphics readiness and underscore the need to assess engine deployment. Project page: https://prinasi.github.io/MeshSuite.
