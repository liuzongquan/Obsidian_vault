---
title: "Revisiting Few-Shot Multimodal Anomaly Detection without Heuristic Pre- and Post-Processing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02050"
tags: ["DiFeMMAD", "多模态异常检测", "少样本"]
---

# Revisiting Few-Shot Multimodal Anomaly Detection without Heuristic Pre- and Post-Processing

提出DiFeMMAD，去掉启发式前后处理，在MVTec 3D-AD少样本定位上提升14-21个点。

[阅读原文](https://arxiv.org/abs/2612.02050)

## 内容

arXiv:2612.02050v1 Announce Type: new
Abstract: Multimodal anomaly detection from spatially aligned RGB and 3D data has progressed rapidly, but leading methods increasingly depend on hand-engineered steps such as background plane removal, generative augmentation, and class-specific smoothing of anomaly maps. Such steps must be adapted for every new product, dataset, or sensor, which runs against the premise of few-shot, multi-class inspection. We ask how much of this machinery is actually needed. Our analysis shows that these steps aid the localization of a state-of-the-art few-shot method but can inhibit its detection, and that plane removal can delete object parts and push detection on individual classes to near chance. Building on this, we present DiFeMMAD, which applies manifold projection to feature embeddings of RGB and surface normals computed directly from the raw point cloud, trained with multimodal patch pasting that synthesizes defects jointly or independently per modality. With no heuristic preprocessing, no generative augmentation, and a single set of hyperparameters for all classes and datasets, we achieve the best PRO-1% localization in every 1-, 2-, and 4-shot setting on MVTec 3D-AD and Eyecandies, improving on published results by 14-21 points on MVTec 3D-AD at comparable image-level detection.
