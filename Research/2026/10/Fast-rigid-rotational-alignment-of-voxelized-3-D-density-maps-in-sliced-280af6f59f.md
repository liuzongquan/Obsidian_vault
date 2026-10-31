---
title: "Fast rigid rotational alignment of voxelized 3-D density maps in sliced Wasserstein distance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39214"
tags: ["刚体对齐", "切片Wasserstein", "3D密度图"]
---

# Fast rigid rotational alignment of voxelized 3-D density maps in sliced Wasserstein distance

提出基于切片最优传输的体素3D密度图快速刚体对齐方法，可在SO(3)上高效计算。

[阅读原文](https://arxiv.org/abs/2610.39214)

## 内容

arXiv:2610.39214v1 Announce Type: cross
Abstract: We develop a fast method for the rigid alignment of voxelized three-dimensional density functions over $\mathsf{SO}(3)$ using sliced optimal transport. Our approach efficiently transforms each density map into a tensor of one-dimensional quantile functions, taken from central slices over the unit sphere, such that the Euclidean distance of the transformed volumes approximates the sliced 2-Wasserstein distance. Our formulation is therefore compatible with existing, fast, voxel-based Euclidean alignment algorithms. We provide theoretical analysis and numerical experiments demonstrating that the sliced 2-Wasserstein distance is a robust metric for comparing three-dimensional shapes and for computing their rigid alignment.
