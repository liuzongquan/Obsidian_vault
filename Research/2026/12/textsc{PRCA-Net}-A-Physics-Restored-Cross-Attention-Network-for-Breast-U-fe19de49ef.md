---
title: "\\textsc{PRCA-Net}: A Physics-Restored Cross-Attention Network for Breast Ultrasound Lesion Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39684"
tags: ["PRCA-Net", "乳腺超声", "交叉注意力"]
---

# \textsc{PRCA-Net}: A Physics-Restored Cross-Attention Network for Breast Ultrasound Lesion Classification

提出双流物理复原交叉注意力网络用于乳腺超声病灶分类，在三个数据集上表现具竞争力。

[阅读原文](https://arxiv.org/abs/2611.39684)

## 内容

arXiv:2611.39684v1 Announce Type: cross
Abstract: Breast ultrasound (BUS) is widely used for lesion assessment, but speckle, depth-dependent attenuation, and acoustic shadowing can hinder automated classification. We propose \textsc{PRCA-Net}: Physics-Restored Cross-Attention Network, a dual-stream framework that learns from physics-based augmented and restored views of a B-mode image. The restored view is generated through adaptive despeckling and attenuation compensation. Independent EfficientNet-B0 encoders extract features from both views, which are integrated using bidirectional cross-attention. To preserve cross-stream correspondence without forcing the representations to become redundant, we introduce a banded cosine alignment loss on corresponding spatial tokens. We further regularize the fused representation with a depth-wise attenuation-consistency loss. Experiments on BUSI, BUS-BRA, and UDIAT demonstrates competitive performance, and ablation studies validate the contributions of the proposed alignment and attenuation-consistency objectives.
