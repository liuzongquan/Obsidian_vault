---
title: "TopoDiSE: Topology-Preserving Representations for Corneal IVCM Diagnosis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38109"
tags: ["TopoDiSE", "角膜共聚焦", "拓扑保持"]
---

# TopoDiSE: Topology-Preserving Representations for Corneal IVCM Diagnosis

提出拓扑保持的角膜共聚焦图像表示框架，用于帕金森病等患者级小样本诊断。

[阅读原文](https://arxiv.org/abs/2611.38109)

## 内容

arXiv:2611.38109v1 Announce Type: cross
Abstract: In vivo corneal confocal microscopy (IVCM) provides a non-invasive view of corneal small-fiber nerve morphology, but Parkinson's disease (PD) diagnostic pipelines often depend on handcrafted nerve statistics, segmentation-derived morphology, and image-level analysis in small cohorts. These designs standardize structure but can bottleneck patient-level representation learning by reducing continuous nerve topology to fixed masks or scalar summaries. We propose TopoDiSE, a topology-preserving representation framework for data-efficient patient-level analysis of Parkinson's disease from IVCM images. TopoDiSE learns a topology-preserving semantic encoder from a broader IVCM pool using nerve-mask-derived topology supervision, with pixel-space diffusion reconstruction as a complementary constraint that keeps the representation tied to full IVCM appearance, adapts it with unsupervised region-specialized continual pretraining for central/whorl organization, and bridges image-level features to patient-level decisions by freezing the original convolutional backbone, adding lightweight adapters, and aggregating regional evidence with Attention-MIL and complementary morphology cues. Across three repeats of patient-level five-fold validation, TopoDiSE achieves accuracies of $0.850 \pm 0.031$, $0.598 \pm 0.072$, and $0.752 \pm 0.057$ for PD diagnosis, H&Y-group prediction, and subtype screening, respectively. These results support topology-preserving IVCM representations for small, regionally structured patient cohorts. Code and experiment configurations are available at https://github.com/wanxueyao/topodise.
