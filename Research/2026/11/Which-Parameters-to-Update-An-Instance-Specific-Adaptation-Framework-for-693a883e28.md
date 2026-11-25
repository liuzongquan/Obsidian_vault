---
title: "Which Parameters to Update? An Instance-Specific Adaptation Framework for Real-World Pansharpening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32450"
tags: ["全色锐化", "测试时适应", "遥感"]
---

# Which Parameters to Update? An Instance-Specific Adaptation Framework for Real-World Pansharpening

提出实例级测试时适应框架，仅更新部分参数组以应对分布漂移，提升多卫星数据全色锐化。

[阅读原文](https://arxiv.org/abs/2611.32450)

## 内容

arXiv:2611.32450v1 Announce Type: new
Abstract: Pansharpening aims to fuse a single observed image pair, comprising a low-resolution multispectral (LRMS) image and a panchromatic (PAN) image, to obtain a high-resolution multispectral (HRMS) image. Recently, deep learning-based methods have achieved significant performance due to their strong capability of extracting nonlinear features. However, distribution shifts between training data and test images can degrade the performance of pretrained pansharpening networks, limiting their generalization in real-world scenarios. In this work, we propose an instance-specific test-time adaptation framework that uses the observed PAN-LRMS pair to select and update only a subset of the pretrained network's parameters. Specifically, the framework uses cross-scoring to identify parameter groups whose updates improve reconstruction across image patches. It then updates the selected groups by minimizing a loss that combines a spectral consistency term with a newly designed spatial consistency term. Experiments show that the adapted networks perform better than their pretrained counterparts and outperform representative state-of-the-art pansharpening methods on GaoFen-2, QuickBird, and WorldView series datasets.
