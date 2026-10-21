---
title: "Neural Implicit Energy Optimization for LiDAR Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28598"
tags: ["LiDAR建图", "神经隐式", "SDF"]
---

# Neural Implicit Energy Optimization for LiDAR Mapping

将神经隐式LiDAR建图表述为形状算子能量泛函优化，提升表面平滑度与保真度。

[阅读原文](https://arxiv.org/abs/2610.28598)

## 内容

arXiv:2610.28598v1 Announce Type: new
Abstract: Neural implicit representations provide memory-efficient signed distance field (SDF) parameterizations for large-scale LiDAR scenes, but the geometry recovered from sparse and often noisy inputs carries jitter and artifacts. Classical geometric optimization techniques resolve such artifacts with surface energy functionals, whose minimizers correspond to smooth surfaces. Motivated by this principle, we formulate neural LiDAR mapping as the optimization of energy functionals over the parameter space of neural implicit representations. Specifically, we regularize the signed distance field with an energy functional defined on the shape operator of its level set, which represents the curvature of the surface, thus encouraging smoothness along the surface. This adapts classical geometric priors to the scale of million-point LiDAR maps. Experiments on large-scale datasets show reconstructions with improved smoothness at preserved geometric fidelity, and no additional inference-time cost. The code is publicly available at \href{https://github.com/HrishikeshVish/nieo}{https://github.com/HrishikeshVish/nieo}
