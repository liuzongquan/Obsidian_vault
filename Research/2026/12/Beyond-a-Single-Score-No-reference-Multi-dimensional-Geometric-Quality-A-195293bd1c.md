---
title: "Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01291"
tags: ["MDGQA-Net", "点云质量评估", "多维"]
---

# Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds

提出从清洁度、结构保真、表面保真与采样规整四维评估去噪点云质量，用MLLM构建MDG-Set并训练无参考评估网络。

[阅读原文](https://arxiv.org/abs/2612.01291)

## 内容

arXiv:2612.01291v1 Announce Type: new
Abstract: Point cloud denoising aims to suppress noise and outliers while preserving the underlying geometric structure. However, whether in a full-reference or no-reference manner, existing geometric quality assessment methods for denoised point clouds predominantly rely on a single overall metric. Consequently, they fail to pinpoint specific geometric defects in denoised point clouds, offering limited guidance for the design and optimization of denoising algorithms. In this paper, we argue that the geometric quality of denoised point clouds should be assessed across four complementary dimensions: cleanliness, structural fidelity, surface fidelity, and sampling regularity. Accordingly, we first employ a multimodal large language model (MLLM) to construct a multi-dimensional geometric quality assessment dataset (MDG-Set) for denoised point clouds, which contains four-dimensional quality scores, a summary quality score, and textual rationales for geometric defects. Then, we propose a multi-dimensional geometric quality assessment network MDGQA-Net to evaluate geometric quality of denoised point clouds across the four dimensions, without requiring clean ground-truth. Furthermore, to help MDGQA-Net learn richer geometric quality representations, we introduce a MLLM-assisted multimodal teacher (MAMT) that integrates 3D point clouds, 2D projections, and textual rationales to guide the MDGQA-Net through feature and score distillation. Moving beyond existing single-score evaluation metrics, our framework offers a no-reference and interpretable paradigm for fine-grained geometric quality assessment of denoised point clouds.
