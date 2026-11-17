---
title: "Med-DisSeg: A Dispersion-Driven Framework for Fine-Grained Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14579"
tags: ["Med-DisSeg", "色散损失", "医学分割"]
---

# Med-DisSeg: A Dispersion-Driven Framework for Fine-Grained Medical Image Segmentation

提出色散驱动医学分割框架Med-DisSeg，用轻量Dispersive Loss增强特征可分性，五个数据集验证有效。

[阅读原文](https://arxiv.org/abs/2605.14579)

## 内容

arXiv:2605.14579v2 Announce Type: replace
Abstract: Accurate medical image segmentation is essential for quantitative image analysis and precision medicine. However, the visual similarity between target regions and surrounding tissues leads segmentation models to learn overly compact feature representations, limiting feature separability in the embedding space. This insufficient separability causes segmentation models to generate ambiguous activation maps and imprecise segmentation results. To address this issue, we propose Med-DisSeg, a dispersion-driven medical image segmentation framework that learns more separable feature representations, thereby enabling more accurate reconstruction of fine structures and boundaries. Within Med-DisSeg, a lightweight Dispersive Loss is introduced as an auxiliary regularizer to encourage more dispersed and separable feature representations. Building on these dispersion-regularized representations, the encoder strengthens structure-relevant responses through joint channel and spatial modeling, while the decoder performs multi-scale adaptive calibration to preserve complementary local details and contextual information. Together, these components improve the segmentation of small, deformable, and boundary-ambiguous targets. Extensive experiments on five public datasets covering three imaging modalities demonstrate the effectiveness and robustness of Med-DisSeg across diverse medical image segmentation tasks. The source code and pretrained models will be released upon acceptance.
