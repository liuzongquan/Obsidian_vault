---
title: "Domain-Adaptive Deep Joint Source-Channel Coding for Image Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.28907"
tags: ["Deep JSCC", "域自适应", "无线信道"]
---

# Domain-Adaptive Deep Joint Source-Channel Coding for Image Classification

提出域自适应Deep JSCC方法，用类对抗对齐与伪标签对比学习提升目标域分类。

[阅读原文](https://arxiv.org/abs/2607.28907)

## 内容

arXiv:2607.28907v2 Announce Type: replace-cross
Abstract: Deep joint source--channel coding (Deep JSCC) can suffer from domain shift between training and deployment data. We study single-source domain adaptation for image classification over wireless channels. A Gaussian example shows that improving channel quality does not necessarily improve target-domain accuracy under a fixed source-trained classifier. We further proposed an information objective to reduce domain information while preserving class information. Motivated by the analysis, we develop a domain-adaptive Deep JSCC method that combines class-wise adversarial alignment with pseudo-label supervised contrastive learning. The former uses all target samples to reduce class-conditional domain differences, while the latter selects high-confidence target samples to obtain class-discriminative received representations. We relate these losses to the information objective, and analyze the effects of pseudo-label errors and confidence-based selection. Experiments on SVHN--MNIST and PACS over AWGN and Rayleigh channels demonstrate improved target-domain classification without additional inference-time networks. The proposed method achieves 98.15\% accuracy on SVHN $\rightarrow$ MNIST at 10~dB CSNR.
