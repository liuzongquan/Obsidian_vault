---
title: "AlignHand: Multi-View Hand Reconstruction from a Frozen Monocular Prior"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28979"
tags: ["AlignHand", "多视角手部重建", "冻结先验"]
---

# AlignHand: Multi-View Hand Reconstruction from a Frozen Monocular Prior

提出AlignHand在冻结单目手部重建先验上做跨视角对齐与区域选择性融合，MPVPE分别降低30.1%、29.1%、8.0%。

[阅读原文](https://arxiv.org/abs/2611.28979)

## 内容

arXiv:2611.28979v1 Announce Type: new
Abstract: Modern monocular hand estimators recover detailed 3D meshes from individual images, yet effectively leveraging their predictions across multiple views remains challenging. Independently predicted meshes can disagree in scale, placement, and articulation, limiting the integration of complementary multi-view information. Hence, we present AlignHand, a calibrated multi-view framework that builds on a frozen monocular hand reconstruction prior to align and enhance its predictions. Specifically, AlignHand refines cross-view joint observations and estimates their reliability to establish a shared metric reference for alignment. Once the meshes are brought into a common frame, their complementary surface evidence is selectively fused across anatomical regions, followed by pixel-aligned refinement that predicts bounded residual displacements from local image features. This global-to-local integration enables AlignHand to exploit complementary observations while preserving the strong monocular prior. Extensive experiments on DexYCB-MV, HanCo, and HO3D-Eval-MV demonstrate that AlignHand achieves the lowest MPVPE and MPJPE among the compared methods under the respective evaluation protocols, reducing MPVPE by 30.1%, 29.1%, and 8.0%, respectively, compared with a matched geometry baseline.
