---
title: "Physics-Informed Graph Neural Networks to Reconstruct Local Fields Considering Finite Strain Hyperelasticity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2507.05291"
tags: ["P-DivGNN", "物理信息GNN", "应力场重建"]
---

# Physics-Informed Graph Neural Networks to Reconstruct Local Fields Considering Finite Strain Hyperelasticity

提出物理信息图神经网络P-DivGNN，由宏观应力重建微观局部应力场，较有限元显著加速。

[阅读原文](https://arxiv.org/abs/2507.05291)

## 内容

arXiv:2507.05291v2 Announce Type: replace-cross
Abstract: We propose a physics-informed machine learning framework called P-DivGNN to reconstruct local stress fields at the micro-scale, in the context of multi-scale simulation given a periodic micro-structure mesh and mean, macro-scale, stress values. This method is based in representing a periodic micro-structure as a graph, combined with a message passing graph neural network. We are able to retrieve local stress field distributions, providing average stress values produced by a mean field reduced order model (ROM) or Finite Element (FE) simulation at the macro-scale. The prediction of local stress fields are of utmost importance considering fracture analysis or the definition of local fatigue criteria. Our model incorporates physical constraints during training to constraint local stress field equilibrium state and employs a periodic graph representation to enforce periodic boundary conditions. The benefits of the proposed physics-informed GNN are evaluated considering linear and non linear hyperelastic responses applied to varying geometries. In the non-linear hyperelastic case, the proposed method achieves significant computational speed-ups compared to FE simulation, making it particularly attractive for large-scale applications.
