---
title: "Mesh-Agnostic Refinement Models for Latent Space Encoding of 3D Human Body Shapes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03285"
tags: ["SMPL", "人体形状重建", "网格细化"]
---

# Mesh-Agnostic Refinement Models for Latent Space Encoding of 3D Human Body Shapes

提出无需顶点对应的细化框架，用变分距离梯度修正SMPL人体形状潜码与网格重建。

[阅读原文](https://arxiv.org/abs/2611.03285)

## 内容

arXiv:2611.03285v1 Announce Type: new
Abstract: Parametric human body models such as the Skinned Multi-Person Linear (SMPL) model provide compact representations of human shape and pose, but their reconstructions remain affected by both errors in estimated latent parameters and limitations in the decoder's expressive capacity. We propose a framework for refining these reconstructions by exploiting the geometric discrepancy between an initial decoded surface and a target mesh, without requiring vertex correspondences between them. The framework comprises three complementary approaches. Latent-VaRefine uses varifold-distance gradients to correct the estimated latent code while preserving the original parametric representation. Vertex-VaRefine processes multiscale varifold-gradient features with a DiffusionNet backbone to predict vertex displacements in a canonical pose, yielding an approximately pose-equivariant refinement pipeline. ElaOpt directly optimizes surface deformations under elastic regularization and normal-direction constraints.
