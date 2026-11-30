---
title: "Generating Synthetic Data with Diffusion Models for Writer Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37507"
tags: ["DiffusionPen", "书写人识别", "合成数据"]
---

# Generating Synthetic Data with Diffusion Models for Writer Identification

用DiffusionPen生成书写人条件手写样本，研究扩散合成数据增强对词级书写人识别的影响。

[阅读原文](https://arxiv.org/abs/2611.37507)

## 内容

arXiv:2611.37507v1 Announce Type: new
Abstract: Writer identification aims to determine the author of a handwritten sample based on individual writing characteristics. In this work, we investigate the use of diffusion-based handwritten text generation for data augmentation in offline word-level writer identification, which is particularly useful when lacking data. Specifically, we employ DiffusionPen to synthesize writer-conditioned handwriting samples and study their impact on writer identification performance in both contemporary and historical settings. Experiments are conducted on the CVL dataset and the historical BullingerDB dataset. Our results show that synthetic augmentation consistently improves writer identification accuracy on binarized images, yielding gains of 1.2 percentage points on CVL and 1.33 on Bullinger. Furthermore, we observe that grayscale image representations outperform alternative input representations across all experimental settings, for which synthetic data does not improve performance. We additionally demonstrate that synthetic data is particularly effective in low-resource scenarios, where the relative improvement increases as the amount of available real training data decreases.
