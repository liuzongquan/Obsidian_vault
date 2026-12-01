---
title: "ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39514"
tags: ["ReACE", "场景坐标回归", "局部描述子"]
---

# ReACE: Revisiting Local Descriptors for Accelerated Coordinate Encoding

提出ReACE在ACE框架中融合关键点采样的DINOv2特征与局部描述子，保持快速建图并提升重定位精度。

[阅读原文](https://arxiv.org/abs/2611.39514)

## 内容

arXiv:2611.39514v1 Announce Type: new
Abstract: Scene coordinate regression offers an efficient alternative to hierarchical feature-matching pipelines for visual relocalization by predicting 3D scene coordinates directly from image pixels. Accelerated Coordinate Encoding (ACE) made this practical for on-site mapping by training a compact per-scene regressor over shuffled patch features extracted from a pretrained vision encoder. In this work, we present ReACE, which revisits the use of local descriptors within the ACE paradigm. We investigate how local descriptors can help address the spatial coarseness of foundation backbones by providing both a salient keypoint sampling guide and an informative point-level representation. ReACE samples DINOv2 features at detected keypoints and concatenates them with local descriptors to train a compact regression head. This strategy preserves the rapid mapping and minimal memory footprint of the ACE framework while improving localization accuracy. Across standard indoor and outdoor benchmarks, ReACE outperforms existing scene coordinate regressors with a comparable mapping budget and achieves accuracy competitive with heavy matching pipelines. Through extensive ablations, we analyze the individual contributions of keypoint-guided sampling and descriptor fusion to these accuracy gains. Code is available at https://github.com/yahav6893/ReACE.
