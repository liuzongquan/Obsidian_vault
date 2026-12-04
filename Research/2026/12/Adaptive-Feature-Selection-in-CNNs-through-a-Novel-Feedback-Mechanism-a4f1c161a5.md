---
title: "Adaptive Feature Selection in CNNs through a Novel Feedback Mechanism"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05712"
tags: ["ISFS", "反馈机制", "特征选择"]
---

# Adaptive Feature Selection in CNNs through a Novel Feedback Mechanism

提出图像特定特征选择ISFS，通过反馈门控选择相关滤波器，提升分类准确率与校准。

[阅读原文](https://arxiv.org/abs/2612.05712)

## 内容

arXiv:2612.05712v1 Announce Type: new
Abstract: Convolutional neural networks (CNNs), which have achieved significant success in various visual tasks, are inspired by the architecture of the mammalian vision system. However, unlike CNNs, the visual cortex contains a substantial number of top-down or feedback connections. Inspired by this, recent research has investigated incorporating feedback mechanisms into CNNs. In this paper, we propose a novel feedback mechanism called 'Image-Specific Feature Selection (ISFS)' that leverages feedback to utilize only a relevant subset of filters for the given image. The proposed method operates in two passes: (i) a first feed-forward pass produces an initial prediction and a high-level representation (ii) feedback generator uses these signals to generate channel-wise binary gating signals that modulate features in a second pass, which produces the final prediction. Thus the network, in effect, chooses appropriate features for each image. Through extensive simulations, we show that the feedback improves performance both in terms of better accuracy and improved confidence calibration in classification. We show through simulations using multiple data sets and multiple architectures that the performance of ISFS is better than the state of art methods. We also discuss some interesting aspects of this image specific feature selection mechanism.
