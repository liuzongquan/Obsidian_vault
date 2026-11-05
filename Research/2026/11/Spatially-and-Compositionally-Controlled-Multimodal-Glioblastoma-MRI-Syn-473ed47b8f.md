---
title: "Spatially and Compositionally Controlled Multimodal Glioblastoma MRI Synthesis with Latent Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06540"
tags: ["胶质母细胞瘤", "潜扩散模型", "MRI合成"]
---

# Spatially and Compositionally Controlled Multimodal Glioblastoma MRI Synthesis with Latent Diffusion

提出两阶段潜扩散框架，可控生成胶质母细胞瘤MRI及其肿瘤分割图，ControlNet将汇总FID由42.59降至36.12。

[阅读原文](https://arxiv.org/abs/2611.06540)

## 内容

arXiv:2611.06540v1 Announce Type: new
Abstract: Glioblastoma exhibits substantial heterogeneity in tumour morphology and composition across MRI modalities, often making available clinical datasets highly unbalanced in terms of patient pathologies. We propose a two-stage latent diffusion model (LDM) framework for the generation of explicitly controllable 2D glioblastoma MRI scans. First, a segmentation LDM generates tumour maps conditioned on location, spatial extent, axial position, and subregion composition. Second, a modality-conditioned LDM with ControlNet generates T1, T1Gd, T2, and FLAIR images adhering to the requested segmentation. On a held-out test set, generated segmentations achieved a mean centroid error of 0.842 pixels and a subregion proportion error of 0.795 percentage points. ControlNet improved Fr\'echet inception distance (FID) across all four modalities, reducing pooled FID from 42.59 to 36.12. An expert reader study yielded mean quality ratings of 6.60 for real images, 6.83 for ControlNet-generated images, and 6.77 for fully synthetic images.
