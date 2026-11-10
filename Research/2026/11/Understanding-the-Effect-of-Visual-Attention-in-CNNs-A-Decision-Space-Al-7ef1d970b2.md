---
title: "Understanding the Effect of Visual Attention in CNNs: A Decision-Space Alignment Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10571"
tags: ["决策对齐分数", "CNN注意力", "CIFAR-100"]
---

# Understanding the Effect of Visual Attention in CNNs: A Decision-Space Alignment Perspective

提出决策空间框架与DAS指标，预测CNN视觉注意力对分类margin的影响。

[阅读原文](https://arxiv.org/abs/2611.10571)

## 内容

arXiv:2611.10571v1 Announce Type: cross
Abstract: Visual Attention enhances convolutional neural networks (CNNs) by modulating intermediate features, yet their effects on downstream decisions remain less understood. We present a decision-space framework that models multiplicative attention as an intermediate feature perturbation and derives a first-order prediction of its effect on the target-versus-competitor classification margin. We further introduce the Decision Alignment Score (DAS) to quantify the directional alignment between the perturbation and the local margin gradient. We evaluate the framework on CIFAR-100 using SimAM and CBAM across five popular CNN backbones, ResNet-18, ResNet-20, ResNet-50, ResNet-56, and MobileNetV2. The analysis examines prediction agreement, DAS margin correlations, and downstream activation-state changes. Across most final-attention configurations, predicted and actual margin changes show good agreement, while DAS exhibits positive correlations with actual margin changes. Single-attention experiments further show that prediction agreement and DAS margin correlations depend on attention placement, with stronger associations at later stages.
