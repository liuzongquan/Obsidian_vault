---
title: "From Frozen Features to Gaussian Token Spaces: Gradient-Free Kernel Prediction for Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38700"
tags: ["地球观测", "核预测", "冻结特征"]
---

# From Frozen Features to Gaussian Token Spaces: Gradient-Free Kernel Prediction for Earth Observation

将预训练特征空间变换为各向同性高斯后可用简单核方法预测，无需梯度训练即可比肩SOTA。

[阅读原文](https://arxiv.org/abs/2611.38700)

## 内容

arXiv:2611.38700v1 Announce Type: new
Abstract: To make use of Earth observation (EO) foundation models, users must train a task-specific decoder, and often also fine-tune the foundational encoder for their task. This adds computational cost and can lead to overfitting when labeled examples are scarce. We propose an alternative way to employ pretrained foundation models: we show that one can, without any gradient-based optimization, reorganize the geometry of the pretrained feature space such that it becomes decodable with elementary predictors. Using ideas from self-supervised feature learning, we warp the feature space to give it an isotropic Gaussian distribution, and show that in this transformed space accurate predictions can be made with simple kernel-based prediction. The principle generalizes across different EO foundation models and makes it easy to integrate additional features such as DINOv3 as well as classical handcrafted spectral descriptors. Our approach is computationally very cheap and takes only a few minutes to set up. Across multiple EO benchmarks, its performance is comparable to the state of the art (sometimes even better). Moreover, it remains effective in data-scarce and few-shot settings.
