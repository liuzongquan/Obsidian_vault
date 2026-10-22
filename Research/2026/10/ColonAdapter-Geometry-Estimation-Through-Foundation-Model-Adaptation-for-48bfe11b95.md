---
title: "ColonAdapter: Geometry Estimation Through Foundation Model Adaptation for Colonoscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.22250"
tags: ["ColonAdapter", "结肠镜", "几何基础模型"]
---

# ColonAdapter: Geometry Estimation Through Foundation Model Adaptation for Colonoscopy

自监督微调3D几何基础模型适配结肠镜场景，在相机位姿、单目深度与点图重建上达SOTA。

[阅读原文](https://arxiv.org/abs/2511.22250)

## 内容

arXiv:2511.22250v2 Announce Type: replace-cross
Abstract: Estimating 3D geometry from monocular colonoscopy images is challenging due to non-Lambertian surfaces, moving light sources, and large textureless regions. While recent 3D geometric foundation models eliminate the need for multi-stage pipelines, their performance deteriorates in clinical scenes. These models are primarily trained on natural scene datasets and struggle with specularity and homogeneous textures typical in colonoscopy, leading to inaccurate geometry estimation. In this paper, we present ColonAdapter, a self-supervised fine-tuning framework that adapts geometric foundation models for colonoscopy geometry estimation. Our method leverages pretrained geometric priors while tailoring them to clinical data. To improve performance in low-texture regions and ensure scale consistency, we introduce a Detail Restoration Module (DRM) and a geometry consistency loss. Furthermore, a confidence-weighted photometric loss enhances training stability in clinical environments. Experiments on both synthetic and real datasets demonstrate that our approach achieves state-of-the-art performance in camera pose estimation, monocular depth prediction, and dense 3D point map reconstruction, without requiring ground-truth intrinsic parameters.
