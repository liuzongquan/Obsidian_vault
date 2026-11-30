---
title: "Easy Peeler: Towards Efficient Modular Medical Image Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36211"
tags: ["Easy Peeler", "医学图像配准", "模块化框架"]
---

# Easy Peeler: Towards Efficient Modular Medical Image Registration

Easy Peeler解耦图像表示与形变估计，用预训练编码器和轻量解码器在十个医学配准数据集匹配基线。

[阅读原文](https://arxiv.org/abs/2611.36211)

## 内容

arXiv:2611.36211v1 Announce Type: new
Abstract: Deformable image registration estimates dense spatial correspondences between images and underpins longitudinal analysis, multimodal image fusion, atlas construction, population studies, treatment planning and image-guided intervention. Despite its broad utility, developing specialised registration solutions remains challenging because performance depends strongly on anatomy, imaging modality, dataset characteristics and available computational resources.
We introduce Easy Peeler, a modular image registration framework that decouples image representation from deformation estimation. Easy Peeler combines a fixed pretrained visual encoder with a lightweight transition--decoder that adapts extracted features for dense deformation prediction, eliminating the need to learn task-specific visual representations from scratch.
Across ten public biomedical image registration datasets spanning multiple anatomies, modalities and dimensionalities, Easy Peeler matched or exceeded widely used learning-based baselines while reducing training compute in most settings. These results demonstrate that pretrained visual representations can serve as a reusable foundation for dense correspondence, enabling efficient adaptation across heterogeneous registration tasks.
We release Easy Peeler as an open and reproducible framework designed to make high-performance medical image registration more accessible. By reducing task-specific training requirements and supporting the reuse of pretrained representations, Easy Peeler provides a practical approach to efficient and modular registration across biomedical imaging applications.
