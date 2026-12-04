---
title: "PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05207"
tags: ["PLSS-UDA", "图像去模糊", "域自适应"]
---

# PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring

提出Mean Teacher无监督域自适应去模糊框架PLSS-UDA，用伪标签自选择与亮度损失提升跨域性能。

[阅读原文](https://arxiv.org/abs/2612.05207)

## 内容

arXiv:2612.05207v1 Announce Type: new
Abstract: Deep learning has driven significant advances in image deblurring, yet mainstream supervised methods heavily rely on labeled paired data and suffer from severe domain shift, leading to poor generalization on unseen target domains. To address these challenges, we propose PLSS-UDA, a Mean Teacher-based framework for unsupervised domain-adaptive blind image deblurring. To the best of our knowledge, this is the first work to systematically apply Mean Teacher-based pseudo-labeling to cross-domain deblurring. Specifically, we adopt a Mean-Teacher architecture to generate reliable pseudo-labels for unlabeled target domain data, enabling progressive and robust refinement of deblurring outputs across different domains. We present two core technical innovations to facilitate effective cross-domain learning: First, the Pseudo-Label Self-Selection (PLSS) mechanism leverages no-reference image quality assessment to adaptively filter high-quality pseudo-labels for target domain. This mechanism effectively suppresses noisy pseudo-labels, stabilizes cross-domain training, and alleviates the ineffective learning problem caused by domain distribution discrepancies. Second, we propose an efficient luminance loss term to constrain the luminance consistency of restored images, which eliminates color distortion artifacts and guarantees visual quality stability for cross-domain deblurring results. Extensive experiments demonstrate that our proposed method (PLSS-UDA) achieves state-of-the-art quantitative and qualitative performance on multiple cross-domain benchmark settings.
