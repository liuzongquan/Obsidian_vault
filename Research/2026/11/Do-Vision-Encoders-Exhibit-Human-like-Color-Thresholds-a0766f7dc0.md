---
title: "Do Vision Encoders Exhibit Human-like Color Thresholds?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.16540"
tags: ["颜色阈值", "视觉编码器", "感知对齐"]
---

# Do Vision Encoders Exhibit Human-like Color Thresholds?

评测50余个视觉编码器的色差阈值，发现其与人类感知对齐普遍较弱。

[阅读原文](https://arxiv.org/abs/2607.16540)

## 内容

arXiv:2607.16540v2 Announce Type: replace
Abstract: Understanding and characterizing human color perception is a longstanding research goal. One of the most traditional approaches is looking for the human color discrimination thresholds, the minimum chromatic differences perceptible to human observers. In recent years, deep neural networks have become the standard networks for computer vision tasks. In particular, deep vision encoders, foundation models trained on large-scale visual data, map images into latent feature representations. Despite the widespread use of deep vision encoders, few studies have investigated whether their internal representations exhibit human-like discrimination thresholds. In this work, we present a large-scale exploratory study probing the chromatic sensitivity of more than 50 pretrained vision encoders, including convolutional networks and vision transformers, against human discrimination thresholds. Using controlled chromatic stimuli at multiple chroma levels, we compare model-derived chromatic discrimination thresholds with human discrimination ellipses through a region-overlap metric (mIoU). Our analysis reveals generally weak alignment between model representations and human perceptual thresholds across all model families, with the best mIoU < 0.25. Moreover, we find that self-supervised encoders consistently outperform supervised ones, while language-supervised models show the most polarized behavior, occupying both the top and bottom of the ranking. These findings suggest that human-like chromatic sensitivity does not emerge naturally from current large-scale visual training objectives for any of the analyzed architectures.
