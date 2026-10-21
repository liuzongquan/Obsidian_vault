---
title: "GPU-Accelerated Computation of Persistent Homology for Topological Analysis of Image Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10959"
tags: ["TopoGPU", "持久同调", "GPU加速"]
---

# GPU-Accelerated Computation of Persistent Homology for Topological Analysis of Image Data

提出GPU流式持久同调计算管线TopoGPU，引入分层感知离散Morse匹配，相较Cubical Ripser平均提速53.24倍。

[阅读原文](https://arxiv.org/abs/2610.10959)

## 内容

arXiv:2610.10959v2 Announce Type: replace
Abstract: In recent years, persistent homology has seen rapid adoption in deep learning, yet its computation remains a major bottleneck in network training. This paper introduces TopoGPU, a GPU streaming pipeline that computes persistence diagrams of cubical complexes induced by 2D and 3D images. TopoGPU streams the input image chunk by chunk, processing each chunk with massively parallel GPU kernels on a grid of GPU blocks; the resulting boundary relations are accumulated in host memory, where the CPU performs the boundary matrix reduction. TopoGPU introduces a stratification-aware discrete Morse matching that provably preserves persistent homology under streaming, together with a parallel topological sorting algorithm and a parallel V-path parity algorithm for deriving Morse boundaries on the GPU. TopoGPU outperforms Cubical Ripser, a state-of-the-art method for persistent homology computation, on every benchmark evaluated, achieving an average end-to-end speedup of 53.24x and a maximum of 198.01x. We further integrate TopoGPU into a topology-preserving deep network, demonstrating that it substantially reduces the cost of persistent homology computation during network training. TopoGPU is open source, with pre-built binaries, Google Colab notebooks, and Docker images available at the project's GitHub page: https://github.com/seravee08/GPU-Computation-of-Persistent-Homology-for-Image-Data.
