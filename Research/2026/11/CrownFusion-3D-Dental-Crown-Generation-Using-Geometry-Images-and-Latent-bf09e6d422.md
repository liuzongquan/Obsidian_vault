---
title: "CrownFusion: 3D Dental Crown Generation Using Geometry Images and Latent Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31128"
tags: ["CrownFusion", "牙冠生成", "几何图像"]
---

# CrownFusion: 3D Dental Crown Generation Using Geometry Images and Latent Diffusion

提出CrownFusion用几何图像与潜扩散生成3D牙冠，并发布11513例口内扫描的FDI 16数据集。

[阅读原文](https://arxiv.org/abs/2611.31128)

## 内容

arXiv:2611.31128v1 Announce Type: new
Abstract: We introduce CrownFusion, a latent diffusion model to generate 3D dental crown designs from geometry images, a 2D-grid encoding of surface coordinates. Departing from traditional approaches that use point clouds, our "CrownImage" representation not only unlocks the full power of image-based generative architectures, but also preserves fine geometric detail by operating at far higher spatial resolutions than point clouds to alleviate smoothing artifacts in the 3D generation. Conditioned on jointly learned embeddings of the surrounding dentition, our probabilistic diffusion model produces anatomically plausible crowns with morphological variations tailored to individual patient cases. To accommodate multiple valid designs, we propose an occlusal fit metric based on proximity to the antagonist teeth. We evaluate our method through quantitative experiments and qualitative studies involving expert testimonials. We also release the FDI 16 Crown Dataset, comprising 11,513 annotated intra-oral scans, to support future research in dental CAD.
