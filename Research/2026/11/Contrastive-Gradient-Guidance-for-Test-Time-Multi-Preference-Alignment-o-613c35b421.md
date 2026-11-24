---
title: "Contrastive Gradient Guidance for Test-Time Multi-Preference Alignment of Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28764"
tags: ["CGG", "扩散对齐", "多偏好组合"]
---

# Contrastive Gradient Guidance for Test-Time Multi-Preference Alignment of Diffusion Models

提出测试时组合框架CGG，用偏好专家与反专家的分数差构成对比梯度引导，单尺度即可同时组合五种偏好。

[阅读原文](https://arxiv.org/abs/2611.28764)

## 内容

arXiv:2611.28764v1 Announce Type: new
Abstract: Aligning pre-trained diffusion models with multiple context-dependent preferences requires adapting generation at test time rather than relying on offline fine-tuning, which requires hyperparameter tuning and a new training run for each preference trade-off. Existing approaches compress diverse preferences into a single scalar reward objective for fine-tuning or test-time guidance rather than directly reusing existing generative experts released for different purposes and obtained through different fine-tuning methods. In this work, we propose Contrastive Gradient Guidance (CGG), a test-time compositional generative framework that reformulates multi-preference alignment as a composition of distributions. CGG represents each preference as a contrastive preference pair of favored experts and unfavored anti-experts, whose score difference forms a contrastive gradient guidance signal that combines denoising directions (gradients) from off-the-shelf diffusion models during sampling. Experiments show that CGG reuses pre-trained and fine-tuned models as favored experts or anti-experts to control output style and safety, and that it can be combined with existing sampling-based reward guidance. With a single fixed scale per pair, CGG composes five preferences at once and gives a more balanced trade-off across text-image preference, concept control, photographic fidelity, and safety than offline fine-tuning, weight-space merging, and reward steering.
