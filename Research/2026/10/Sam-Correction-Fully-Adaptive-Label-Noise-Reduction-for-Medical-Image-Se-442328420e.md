---
title: "Sam-Correction: Fully Adaptive Label Noise Reduction for Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32377"
tags: ["SAM-Correction", "标签噪声", "医学分割"]
---

# Sam-Correction: Fully Adaptive Label Noise Reduction for Medical Image Segmentation

用SAM在训练中以协同网络提示迭代修正含噪标注掩码，无需额外干净标注即可提升分割性能。

[阅读原文](https://arxiv.org/abs/2610.32377)

## 内容

arXiv:2610.32377v1 Announce Type: new
Abstract: The quality of the teacher label has a dramatic impact on the outcome of the machine learning process. Medical image segmentation often suffers from a noisy ground truth (GT) mask due to difficulties in consistent annotation. Although a recent study has proposed a promising method to curate the noisy GT mask, this requires additional well-curated GT masks that are not always accessible without the aid of multiple medical experts. As an alternative, we propose SAM-Correction, which utilizes a foundation model to correct the noisy GT mask in a fully adaptive manner instead of manually preparing well-curated masks. In our approach, we progressively mitigate label noise via the segment anything model (SAM), where prompts are given from another segmentation network that we train concurrently. Experiments with various types of label noise derived from actual human annotations demonstrate that SAM-C achieves precise noise reduction and high-performing segmentation models trained thereby. Our method paves the way for robust model training even when clean labels are entirely unavailable.
