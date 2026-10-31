---
title: "BridgeMatch: Conditional Transport Bridges in Matching Matrix Space for 3D Deformable Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.11472"
tags: ["BridgeMatch", "3D配准", "条件传输桥"]
---

# BridgeMatch: Conditional Transport Bridges in Matching Matrix Space for 3D Deformable Registration

提出BridgeMatch在匹配矩阵空间构造条件传输桥，提升非刚性点云配准的对应与精度。

[阅读原文](https://arxiv.org/abs/2609.11472)

## 内容

arXiv:2609.11472v3 Announce Type: replace
Abstract: Non-rigid point cloud registration depends on accurate correspondences under deformation and partial visibility. Existing coarse-to-fine methods use coarse matches to select regions for fine matching, but incorrect selection can remove valid correspondences before refinement. We introduce \paper, a conditional transport framework that connects coarse correspondence estimation to high-resolution matching. A diffusion model first estimates a coarse matching matrix. We lift the complete estimate to a fine-level source matrix and refine its scores with a geometry-conditioned bridge. We consider two bridge formulations: a deterministic endpoint-parameterized flow and a stochastic paired Brownian bridge with endpoint and noise prediction. At each step, the current matrix provides an alignment for the next prediction. Both models reuse backbone features throughout inference. Experiments on 4DMatch and 4DLoMatch show improved correspondence and non-rigid registration accuracy. The models also transfer to CAPE and DeepDeform without target-domain training. Ablations examine the roles of candidate coverage, source initialization, and refinement budget.
