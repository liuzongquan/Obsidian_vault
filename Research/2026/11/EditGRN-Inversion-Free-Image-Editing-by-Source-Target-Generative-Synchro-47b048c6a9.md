---
title: "EditGRN: Inversion-Free Image Editing by Source-Target Generative Synchronization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30224"
tags: ["EditGRN", "免反演编辑", "离散扩散"]
---

# EditGRN: Inversion-Free Image Editing by Source-Target Generative Synchronization

EditGRN在离散空间做源目标生成同步，实现免训练免反演图像编辑并保持背景。

[阅读原文](https://arxiv.org/abs/2611.30224)

## 内容

arXiv:2611.30224v1 Announce Type: new
Abstract: Text-guided image editing faces a persistent trade-off between preserving source content and realizing coherent target semantics. We explore this challenge through training- and inversion-free image editing based on discrete generative models. Existing inversion-free discrete editors primarily rely on post-hoc probability correction, creating a disconnect between local token-level adjustments and globally coherent semantic generation. To bridge this gap, we introduce EditGRN, a training- and inversion-free framework with trajectory-wide source-target generative synchronization in discrete space. EditGRN adopts a dual-branch design---the source branch constructs source references and the target branch generates the target image-enabling trajectory-wide synchronization between the two. Exploiting GRN's ability to recover clean tokens from arbitrary binary corruptions, the source branch directly constructs corrupted source states at each refinement step to extract useful editing features, without recovering a specific source-generation trajectory. The target branch synchronizes with the source branch through the same corruption schedule, fusing the corresponding source context with editable representations intra-model. By synchronizing source context with target generation along the entire trajectory, our approach faithfully preserves the background while producing high-quality edits that blend seamlessly with the surrounding scene through intra-model fusion. PIE-Bench show state-of-the-art performance on background preservation and text alignment across diverse editing tasks against continuous and discrete baselines.
