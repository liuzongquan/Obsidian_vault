---
title: "How Vector, Matrix, and Tensor Representations Shape Reconstruction Error"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.24009"
tags: ["低秩近似", "重构误差", "张量表示"]
---

# How Vector, Matrix, and Tensor Representations Shape Reconstruction Error

提出误差正交分解框架，说明向量/矩阵/张量表示如何影响重构误差的幅度与构成。

[阅读原文](https://arxiv.org/abs/2607.24009)

## 内容

arXiv:2607.24009v3 Announce Type: replace
Abstract: Multidimensional signals, compressed as vectors, matrices, or tensors by low-rank approximation, are judged by the reconstruction error, a single value that cannot reveal what was lost. We ask how the representation shapes this error. Magnitude: the representation sets the allowed approximations and hence the least achievable error, not the error of a given reconstruction; tighter nested constraints add exactly new loss. Composition: at equal magnitude, even for one reconstruction, the error composition can differ with the representation; a truncated unfolding loses only directions as a matrix but only interaction as a tensor. Both follow from one orthogonal decomposition of the squared error, generalized to any order, into coefficient distortion, interaction loss, directional loss, and out-of-model leakage. On microphone-array data, compressions of comparable error differed in composition and in the tasks they harmed, and the composition predicted direction-finding damage far better than the error magnitude, though not on three other datasets.
