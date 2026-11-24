---
title: "From Dense to Sparse: Morton-Ordered Sparse Mapping for Efficient 3D Mesh Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28913"
tags: ["SPAC", "3D-BPE", "稀疏网格生成"]
---

# From Dense to Sparse: Morton-Ordered Sparse Mapping for Efficient 3D Mesh Generation

提出稀疏SDF词表SPAC，结合3D-BPE合并相邻面片模式与Morton序列化，平均LLM序列长度减少45.4%。

[阅读原文](https://arxiv.org/abs/2611.28913)

## 内容

arXiv:2611.28913v1 Announce Type: new
Abstract: Unified 3D understanding and generation require compact sequences preserving spatial structure. Dense grids yield long sequences, while serialization can separate spatial neighbors. We propose Sparse Proximity Aware Compression (SPAC), a shared sparse SDF vocabulary combining sparse encoding with reversible spatial merging. A Sparse SDF VQ-VAE quantizes near-surface features while retaining explicit coordinates, using reconstruction supervision for surface fidelity and detail. 3D Byte-Pair Encoding (3D-BPE) merges recurring face-adjacent patterns using relative offsets before serialization. Macro tokens expand exactly into leaf tokens and coordinates. After Morton serialization, a shared LLM reads geometry for captioning and predicts tokens that decode into meshes for text-conditioned generation. With fixed geometry, architecture, and band width in voxels, sparse encoder cost grows approximately quadratically with resolution. 3D-BPE reduces mean complete LLM sequence length by 45.4 percent, including coordinates, text, and control tokens. SPAC achieves strong results in both 3D captioning and text-conditioned mesh generation. Ablations show gains over leaf tokens and Morton 1D-BPE in both tasks. The project page at https://yangjj007.github.io/spac/ .
