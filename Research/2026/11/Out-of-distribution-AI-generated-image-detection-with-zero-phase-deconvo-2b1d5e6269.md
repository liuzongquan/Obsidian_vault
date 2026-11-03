---
title: "Out-of-distribution AI-generated image detection with zero-phase deconvolution for residual whitening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00043"
tags: ["AI图像检测", "零相位反卷积", "残差白化"]
---

# Out-of-distribution AI-generated image detection with zero-phase deconvolution for residual whitening

通过零相位反卷积白化噪声残差去除生成器指纹，分布外检测平均提升12.6%。

[阅读原文](https://arxiv.org/abs/2611.00043)

## 内容

arXiv:2611.00043v1 Announce Type: cross
Abstract: Current AI-generated image detection methods struggle in out-of-distribution testing conditions because detectors are usually not robust when evaluated on generators not included in the training set. This work explores a way to mitigate the forensic bias between sources of images -whether real or generated -by removing generator-specific fingerprints. This new training process can be approximated by pre-processing involving a deconvolution operation designed to remove correlated noise patterns inducing loss of generalization. Indeed, we show that whitening the spatial distribution of the image noise residuals can significantly improve the performance of detectors on images coming from generators unseen during training. In particular, an end-to-end CNN model trained on whitened image residuals improves detection by 12.6% on average compared to a training involving original images.
