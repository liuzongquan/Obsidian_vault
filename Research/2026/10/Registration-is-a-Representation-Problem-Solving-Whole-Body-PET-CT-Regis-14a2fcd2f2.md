---
title: "Registration is a Representation Problem: Solving Whole-Body PET/CT Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18804"
tags: ["anatomix", "PET/CT配准", "PSMAReg"]
---

# Registration is a Representation Problem: Solving Whole-Body PET/CT Registration

用3D基础模型anatomix生成逐体素语义表征并结合分割身份驱动迭代配准，无需任务训练即在Learn2Reg PSMAReg挑战赛排名第一。

[阅读原文](https://arxiv.org/abs/2610.18804)

## 内容

arXiv:2610.18804v2 Announce Type: replace
Abstract: Raw image intensities are a poor surrogate for similarity across images in correspondence problems. Further, while auxiliary segmentation labels can provide semantic identification and improve matching, they can assign only coarse identities to fine-grained anatomy and often cover only a subset of structures, particularly in whole-body settings. We present an approach that instead establishes correspondence using complementary representations of anatomy and demonstrate its utility for longitudinal whole-body PET/CT registration in the Learn2Reg 2026 PSMAReg Challenge. We use our 3D foundation model, anatomix, to derive fine-grained, per-voxel semantic representations that are consistent across volumes and further employ off-the-shelf segmentation models to obtain coarse anatomical identities. Together, these representations drive a GPU-accelerated iterative registration solver (FireANTs) in a hybrid multistage framework: the first stage estimates alignment from dense multi-channel features, after which a second refines the deformation using both anatomix- and segmentation-based losses. Lastly, because registration should not introduce non-biological tumor volume changes across time, we develop lesion-specific, component-wise volume preservation schemes. Without any task-specific training, our system placed first on the PSMAReg Challenge leaderboard. Code and interactive visualizations are available at https://www.neeldey.com/reps-for-reg.
