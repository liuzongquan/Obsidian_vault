---
title: "Mamba2D: A Natively Multi-Dimensional State-Space Model for Vision Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2412.16146"
tags: ["Mamba2D", "状态空间模型", "2D扫描"]
---

# Mamba2D: A Natively Multi-Dimensional State-Space Model for Vision Tasks

从多维数据重新推导选择性状态空间，采用原生2D扫描并与低分辨率注意力混合，ImageNet-1K上M2D-S达85.3%。

[阅读原文](https://arxiv.org/abs/2412.16146)

## 内容

arXiv:2412.16146v5 Announce Type: replace
Abstract: State-Space Models (SSMs) have emerged as an efficient alternative to transformers, yet existing visual SSMs retain deeply ingrained biases from their origins in natural language processing. In this paper, we address these limitations by introducing M2D-SSM, a ground-up re-derivation of selective state-space techniques for multidimensional data. Unlike prior works that apply 1D SSMs directly to images through arbitrary rasterised scanning, our M2D-SSM employs a single 2D scan that factors in both spatial dimensions natively. We pair M2D-SSM blocks at high resolution with vanilla attention at low resolution in a hybrid backbone, allowing each mechanism to operate in its optimal regime without restriction. Across dense prediction tasks, where the choice of token mixer is most consequential, Mamba2D achieves 52.2 box AP on MS-COCO object detection (3$\times$ schedule) and 51.7 mIoU on ADE20K segmentation. On ImageNet-1K classification, M2D-T reaches 84.0% top-1 with only 27M parameters and M2D-S 85.3%, matching or exceeding all prior SSM-based vision models at comparable size. Code and models are available at https://github.com/cocoalex00/Mamba2D.
