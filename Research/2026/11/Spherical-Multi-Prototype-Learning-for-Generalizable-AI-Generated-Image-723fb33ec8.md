---
title: "Spherical Multi-Prototype Learning for Generalizable AI-Generated Image Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37378"
tags: ["PE-SMP", "AI图像检测", "球面多原型"]
---

# Spherical Multi-Prototype Learning for Generalizable AI-Generated Image Detection

提出PE-SMP球面多原型学习，用冻结感知编码器检测AI生成图像并提升跨域泛化。

[阅读原文](https://arxiv.org/abs/2611.37378)

## 内容

arXiv:2611.37378v1 Announce Type: new
Abstract: AI-generated image detection requires generalization and robustness to unseen scenarios. Many existing detectors rely on low-level forensic traces that common post-processing can weaken or erase. Some detectors draw on pretrained vision models to distinguish real from generated images. However, such methods may underuse the rich semantic structure of the learned representations, limiting generalization to unseen scenarios. To address this challenge, we propose PE-SMP, which pairs a frozen Perception Encoder(PE) with a Spherical Multi-Prototype (SMP) head. Its design is guided by two observations of PE features. First, real and generated feature centroids exhibit systematic angular offsets within semantic classes. Second, these offsets structure exhibit a shared direction, with residual directions that align more closely among semantically related classes. To exploit this structure in pretrained features, we design SMP to learn paired real and fake prototypes for each visual context using shared and local offsets. It aggregates angular distance differences across prototype pairs through soft routing. Extensive experiments show that PE-SMP, trained solely on GenImage SD v1.4, outperforms prior baselines by 23.88% across seven benchmarks and remains robust to common post-processing. SMP also improves mean accuracy in all five tested pretrained backbone configurations. The code will be available at https://github.com/guokun111/PE-SMP.
