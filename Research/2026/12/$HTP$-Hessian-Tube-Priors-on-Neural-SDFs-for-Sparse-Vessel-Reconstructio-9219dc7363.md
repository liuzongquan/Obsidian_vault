---
title: "$HTP$: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00468"
tags: ["Hessian先验", "神经SDF", "血管重建"]
---

# $HTP$: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction

提出尺度不变的Hessian管状先验HTP约束神经SDF，缓解稀疏标注下细小血管重建的断裂与粘连。

[阅读原文](https://arxiv.org/abs/2612.00468)

## 内容

arXiv:2612.00468v1 Announce Type: new
Abstract: Accurately reconstructing a vessel from sparse annotations is an ill-posed problem and often fails to model thin, highly-branched anatomies due to discrete resolutions, and results in disconnected vessel segments, and merging of nearby vessels. Neural signed distance functions (SDFs) offers to represent vascular geometry as continuous surface independent of the grid resolution, and uses various first- and second-order regularizing terms such as eikonal, curvatures, and Hessians to enforce smoothness, connectivity, and tubularity on the learned SDF. However, they do not resolve inter-slice ambiguity for vessels: mean curvature shrinks thin tubes, singular-Hessian penalties vanish on exact SDFs, and zero Gaussian curvature leads to planar sheets. To address these challenges, we introduce $HTP$, a scale-invariant Hessian prior that biases neural SDFs toward tubular geometry without penalizing small-vessels. Specifically, we formulate tubular energy as a ratio of Gaussian and squared mean curvature of the vessel surface, and spatially modulate it within unobserved regions to promote tubularity while preventing flat sheets and floaters or islands. We evaluate $HTP$ for sparse reconstruction across diverse anatomies spanning cerebral vessels, airways, and brain aneurysms. Our method consistently outperforms existing regularizers on Dice, and clDice, while remaining within 0.5\% Dice of dense reconstruction. Moreover, we demonstrate the utility of our sparsely reconstructed vessels by using it to train a latent diffusion model conditioned on vessel-attributes, such as radius, and length, enabling realistic, and controllable synthesis of 3D vasculatures. The code is available at: https://github.com/sinAshish/Hessian\_Vessel\_Priors.
