---
title: "Decoding Frozen Vision Representations for Training-Free Few-Shot Pineapple Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28442"
tags: ["菠萝检测", "少样本检测", "冻结视觉模型"]
---

# Decoding Frozen Vision Representations for Training-Free Few-Shot Pineapple Detection

提出免训练少样本菠萝检测器，直接解码冻结视觉基础模型特征并发布航拍种植园数据集。

[阅读原文](https://arxiv.org/abs/2611.28442)

## 内容

arXiv:2611.28442v1 Announce Type: cross
Abstract: Few-shot object detection in agricultural imagery is hampered by dense vegetation, repeated patterns, and scarce annotations. We present a training-free detector that turns dense features from frozen visual foundation models directly into detections, without fine-tuning, a learned head, or external proposals: a whitened foreground-background direction estimated from annotated support images scores every query patch, and the score field is decoded with an adaptive threshold and support-derived geometry. We also test whether predicted relative depth can be fed directly to RGB-pretrained frozen encoders. On aerial pineapple imagery, the detector outperforms PET-DINO and GeCo2 at every evaluated support size; at K=40, predicted depth alone reaches 92% of the RGB performance with DINOv2, and RGB-depth fusion lowers counting error for both encoders. We release the Pineapple Plantation dataset (4,908 aerial frames, 1,995 annotated with 17,609 boxes, predicted depth, leakage-aware splits) and analyse transfer to two further agricultural datasets.
