---
title: "Skeleton-to-Image Encoding: Enabling Skeleton Representation Learning via Vision-Pretrained Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05963"
tags: ["S2I编码", "骨架动作识别", "视觉预训练迁移"]
---

# Skeleton-to-Image Encoding: Enabling Skeleton Representation Learning via Vision-Pretrained Models

提出骨架到图像编码S2I，将骨架序列转为图像格式以复用视觉预训练模型，NTU-60/120等数据集验证有效。

[阅读原文](https://arxiv.org/abs/2603.05963)

## 内容

arXiv:2603.05963v3 Announce Type: replace
Abstract: Recent advances in large-scale pretrained vision models have demonstrated impressive capabilities across a wide range of downstream tasks, including cross-modal and multi-modal scenarios. However, their direct application to 3D human skeleton data remains challenging due to fundamental differences in data format. Moreover, the scarcity of large-scale skeleton datasets and the need to incorporate skeleton data into multi-modal action recognition without introducing additional model branches present significant research opportunities. To address these challenges, we introduce Skeleton-to-Image Encoding (S2I), a novel representation that transforms skeleton sequences into image-like data by partitioning and arranging joints based on body-part semantics and resizing to standardized image dimensions. This encoding enables, for the first time, the use of powerful vision-pretrained models for self-supervised skeleton representation learning, effectively transferring rich visual-domain knowledge to skeleton analysis. While existing skeleton methods often design models tailored to specific, homogeneous skeleton formats, they overlook the structural heterogeneity that naturally arises from diverse data sources. In contrast, our S2I representation offers a unified image-like format that naturally accommodates heterogeneous skeleton data. Extensive experiments on NTU-60, NTU-120, and PKU-MMD demonstrate the effectiveness and generalizability of our method for self-supervised skeleton representation learning, including under challenging cross-format evaluation settings.
