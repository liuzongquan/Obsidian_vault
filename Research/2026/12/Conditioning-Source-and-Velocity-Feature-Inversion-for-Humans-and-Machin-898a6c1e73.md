---
title: "Conditioning Source and Velocity: Feature Inversion for Humans and Machines"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38038"
tags: ["特征反演", "流匹配", "拆分推理"]
---

# Conditioning Source and Velocity: Feature Inversion for Humans and Machines

研究拆分推理中的特征反演能力，用特征不确定网络加流匹配生成可读图像，LPIPS/DISTS/FID均优于基线。

[阅读原文](https://arxiv.org/abs/2611.38038)

## 内容

arXiv:2611.38038v1 Announce Type: new
Abstract: In split inference, where a device sends features instead of images, feature inversion is studied as an attack. We study it as a capability: recovering images that humans can view and off-the-shelf vision models can analyze. Features are underdetermined representations of input images. Restoring images from features alone requires generation of plausible details. Where should generation start, and what should steer it? Recent black-box methods start from noise unrelated to the features, or start from a predicted point and then generate without features. With flow matching, we let the features answer both aspects: a feature uncertainty network (FUN) predicts a Gaussian source with a structured covariance, and feature informed transport (FIT) carries its samples to images with a velocity conditioned on the features. Trained without a perceptual loss, and tested on five networks including ConvNeXt and DINOv3, our method outperforms all baselines in LPIPS, DISTS, and FID, and maintains the best average performance on downstream utility. The outperformance holds, and in most cases grows, for defended and compressed features. These results challenge the conventional understanding of the utility of features and their role in privacy preservation.
