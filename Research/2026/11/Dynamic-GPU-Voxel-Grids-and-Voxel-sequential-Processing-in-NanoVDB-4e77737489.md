---
title: "Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08665"
tags: ["NanoVDB", "动态拓扑", "体素网格"]
---

# Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB

为NanoVDB引入GPU原生动态拓扑更新与体素顺序访问，毫秒级重建数亿体素稀疏网格。

[阅读原文](https://arxiv.org/abs/2611.08665)

## 内容

arXiv:2611.08665v1 Announce Type: cross
Abstract: We introduce two fundamental advances to the NanoVDB data structure: dynamic GPU-native topological updates, and a voxel-sequential access paradigm that dramatically accelerates point-wise and stencil-based operators on sparse grids. NanoVDB's linearized memory layout has delivered strong GPU performance, and the Index-Grid concept introduced in the fVDB framework [Williams et al 2024] provided topology/data separation and optimal compactness of storage in sparse machine learning workloads. However, all these prior iterations of NanoVDB assume a static topology that has precluded use of this data structure in simulation and dynamic geometric processes. We eliminate this limitation by introducing a suite of dynamic topology operators -- morphological dilation, grid merging, pruning, and cross-resolution coarsening and refinement. These operators use bit-parallel algorithms to reconstruct grids containing hundreds of millions of voxels in just a few milliseconds.
We also introduce a voxel-sequential access paradigm and data structure for GPU kernels operating on sparse data. We stream active voxels as a flat linear sequence, minimizing or eliminating the need for tree traversal in the process. This achieves compute density and regularity that allow even complex stencil-based operators to approach peak memory bandwidth, with minimal storage overhead. Together, these contributions remove the read-only constraint from NanoVDB, establishing it as a high-performance primary representation for dynamic GPU simulation and geometry manipulation. We evaluate the efficacy of our newly introduced operators in benchmarks sourced from applications such as 3D reconstruction, fluid simulation, and large-scale mesh voxelization.
