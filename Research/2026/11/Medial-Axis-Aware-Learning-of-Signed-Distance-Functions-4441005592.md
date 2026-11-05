---
title: "Medial Axis Aware Learning of Signed Distance Functions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16512"
tags: ["符号距离函数", "中轴", "变分方法"]
---

# Medial Axis Aware Learning of Signed Distance Functions

提出显式考虑中轴跳集的变分方法，结合Ambrosio-Tortorelli相场近似与神经网络求全局高精度SDF。

[阅读原文](https://arxiv.org/abs/2604.16512)

## 内容

arXiv:2604.16512v3 Announce Type: replace
Abstract: We propose a novel variational method to compute a highly accurate global signed distance function (SDF) to a given point cloud. To this end, the jump set of the gradient of the SDF, which coincides with the medial axis of the surface, is explicitly taken into account through a higher-order variational formulation that enforces linear growth along the gradient direction away from this discontinuity set. The eikonal equation and the zero-level set of the SDF are enforced as constraints. To make this variational problem computationally tractable, a phase field approximation of Ambrosio-Tortorelli type is employed. The associated phase field function implicitly describes the medial axis. The method is implemented for surfaces represented by unoriented point clouds using neural network approximations of both the SDF and the phase field. Experiments demonstrate the method's accuracy both in the near field and globally. Quantitative and qualitative comparisons with other approaches show the advantages of the proposed method.
