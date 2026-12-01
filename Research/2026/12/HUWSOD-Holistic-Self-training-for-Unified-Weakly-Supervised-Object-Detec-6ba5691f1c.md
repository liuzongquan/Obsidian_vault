---
title: "HUWSOD: Holistic Self-training for Unified Weakly Supervised Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2406.19394"
tags: ["HUWSOD", "弱监督检测", "自训练"]
---

# HUWSOD: Holistic Self-training for Unified Weakly Supervised Object Detection

提出无需离线候选框的整体自训练弱监督目标检测框架，性能可比主流方法。

[阅读原文](https://arxiv.org/abs/2406.19394)

## 内容

arXiv:2406.19394v2 Announce Type: replace
Abstract: Weakly supervised object detection~(WSOD) trains object detectors using only image-level annotations. Most existing methods rely on offline object proposals to generate candidate regions and suffer from unstable optimization that can converge to poor local optima. We present HUWSOD, a unified, high-capacity WSOD framework with holistic self-training. The framework is self-contained and requires neither external proposal modules nor additional supervision. First, a self-supervised proposal generator and an autoencoder proposal generator, equipped with a multi-rate resampling pyramid, hypothesize object locations. They replace traditional proposals and enable end-to-end training and inference. Second, holistic self-training combines step-wise entropy minimization with consistency-constraint regularization to progressively refine detection scores and box coordinates while enforcing agreement between predictions from stochastic augmentations of the same image. Extensive experiments on PASCAL VOC and MS COCO show that HUWSOD is competitive with state-of-the-art WSOD methods without offline proposals or additional data. With class-agnostic ground-truth bounding boxes, its upper-bound performance approaches that of Faster R-CNN, demonstrating the potential to attain fully supervised accuracy. We further find that randomly initialized boxes, although substantially different from carefully designed offline proposals, can serve as effective object candidates for WSOD training.
