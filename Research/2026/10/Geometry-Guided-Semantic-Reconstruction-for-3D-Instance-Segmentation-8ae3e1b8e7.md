---
title: "Geometry-Guided Semantic Reconstruction for 3D Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16122"
tags: ["3D实例分割", "语义重建", "几何调制"]
---

# Geometry-Guided Semantic Reconstruction for 3D Instance Segmentation

提出几何引导语义重建与几何调制注入，在ScanNetV2/200全数据与少样本达SOTA。

[阅读原文](https://arxiv.org/abs/2610.16122)

## 内容

arXiv:2610.16122v1 Announce Type: new
Abstract: 3D instance segmentation requires representations that are both geometrically structured and semantically discriminative. Pure 3D encoders model spatial structure well but often lack strong appearance semantics, while directly lifting 2D priors into 3D by concatenation injects rich semantics without ensuring that they align well with the underlying 3D structure. In this paper, we address this problem by formulating 2D-to-3D semantic transfer as a \textbf{masked semantic reconstruction} task. Specifically, we mask a subset of background lifted 2D priors and train the 3D encoder to recover the missing semantic priors, providing explicit supervision for distilling rich 2D semantics into the 3D backbone. We further propose \textbf{geometry-modulated semantic injection}, which uses raw 3D geometry to modulate lifted 2D priors before sparse encoding, so that geometry explicitly controls semantic injection and alleviates the distribution gap between 2D semantic features and 3D geometric features. Experiments on two baseline frameworks demonstrate that the proposed method achieves state-of-the-art results in both full-data and few-shot settings on ScanNetV2 and ScanNet200. Code is publicly available at https://github.com/yharoldsu0627/Geometry\_Guided\_Semantic\_Reconstruction
