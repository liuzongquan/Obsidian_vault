---
title: "Deep Learning for Atmospheric Turbulence Mitigation: A Comparison Between GANs and Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19274"
tags: ["大气湍流", "GAN", "Transformer"]
---

# Deep Learning for Atmospheric Turbulence Mitigation: A Comparison Between GANs and Transformers

在SOTIS数据集上对比GAN与Transformer去大气湍流效果，GAN在严重退化场景更优，Transformer在中高质量与几何畸变校正上更好。

[阅读原文](https://arxiv.org/abs/2610.19274)

## 内容

arXiv:2610.19274v1 Announce Type: cross
Abstract: Atmospheric turbulence creates complex spatial and temporal distortions that significantly reduce image quality. This work compares two deep learning methods for turbulence reduction: Generative Adversarial Networks (GANs) and Transformer-based models. Both methods are trained and tested on the SOTIS dataset, which includes multi-frame sequences under different turbulence conditions with ground truth references. Our results show an important finding: GAN-based models perform better in severely degraded, low-quality situations, while Transformer-based models achieve better results in moderate to high-quality settings, especially in correcting geometric distortions. We also enhance the Turbulence Mitigation Transformer (TMT) by introducing a refined training strategy, an augmented input design that includes a temporally averaged frame as prior structural information, and a modified loss function that incorporates the Structural Similarity Index (SSIM). These improvements lead to consistent performance gains across various turbulence conditions. Overall, this study provides an in-depth evaluation of deep learning methods for turbulence reduction and offers practical guidance for selecting models in different imaging environments.
