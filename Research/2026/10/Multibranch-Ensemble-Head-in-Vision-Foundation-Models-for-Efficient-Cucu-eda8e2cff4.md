---
title: "Multibranch Ensemble Head in Vision Foundation Models for Efficient Cucumber Phenological Stage Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37118"
tags: ["DINOv2", "多分支集成", "黄瓜分期"]
---

# Multibranch Ensemble Head in Vision Foundation Models for Efficient Cucumber Phenological Stage Classification

提出多分支集成头适配DINOv2等视觉基础模型，黄瓜物候期分类以22.3M参数达Macro F1 0.978。

[阅读原文](https://arxiv.org/abs/2610.37118)

## 内容

arXiv:2610.37118v1 Announce Type: new
Abstract: Vision Foundation Models (VFMs) pretrained with self-supervised learning, such as DINOv2, provide highly transferable features, yet adapting them to small, domain-shifted datasets is still challenging. We propose a regularizing multibranch ensemble head: a training and inference scheme that pairs low- and high-capacity branches, samples a single branch stochastically at each training step, and averages both branches in probability space at inference. The design adds negligible parameters and essentially no inference overhead over a single heavy head, while improving the accuracy-efficiency trade-off under data-scarce conditions. Accurate classification of plant growth stages is critical for precision agriculture, enabling timely decisions on fertilization, irrigation, and harvesting. Therefore, as a challenging practical case we use cucumber phenological stage classification, in which flowers and fruits are frequently occluded by foliage, and stage transitions manifest primarily as subtle changes in leaf morphology. The NALEF Food Safety dataset contains images of five cucumber growth stages captured under diverse real-world conditions. On it we evaluate a broad range of backbones, including DINOv2 and DINOv3 ViT and ConvNeXt variants, against strongly supervised counterparts (ResNet, EfficientNet, ViT). The proposed DINOv2 ViT-S with multibranch head achieves a Macro F1 of 0.978 and Cohen's Kappa of 0.971, matching the performance of models more than ten times larger in parameters and GFlops, while requiring only 12.2 GFlops and 22.3M parameters, making it deployable on smartphones and edge devices for phenological stage classification.
