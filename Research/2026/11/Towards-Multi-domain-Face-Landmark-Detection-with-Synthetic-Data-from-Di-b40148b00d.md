---
title: "Towards Multi-domain Face Landmark Detection with Synthetic Data from Diffusion model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2401.13191"
tags: ["人脸关键点", "扩散模型", "合成数据"]
---

# Towards Multi-domain Face Landmark Detection with Synthetic Data from Diffusion model

用扩散模型生成多域对齐的人脸-关键点配对数据，再微调检测器实现卡通等多域关键点检测。

[阅读原文](https://arxiv.org/abs/2401.13191)

## 内容

arXiv:2401.13191v2 Announce Type: replace
Abstract: Recently, deep learning-based facial landmark detection for in-the-wild faces has achieved significant improvement. However, there are still challenges in face landmark detection in other domains (e.g. cartoon, caricature, etc). This is due to the scarcity of extensively annotated training data. To tackle this concern, we design a two-stage training approach that effectively leverages limited datasets and the pre-trained diffusion model to obtain aligned pairs of landmarks and face in multiple domains. In the first stage, we train a landmark-conditioned face generation model on a large dataset of real faces. In the second stage, we fine-tune the above model on a small dataset of image-landmark pairs with text prompts for controlling the domain. Our new designs enable our method to generate high-quality synthetic paired datasets from multiple domains while preserving the alignment between landmarks and facial features. Finally, we fine-tuned a pre-trained face landmark detection model on the synthetic dataset to achieve multi-domain face landmark detection. Our qualitative and quantitative results demonstrate that our method outperforms existing methods on multi-domain face landmark detection.
