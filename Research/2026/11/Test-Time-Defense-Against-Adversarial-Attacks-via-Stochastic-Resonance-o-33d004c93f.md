---
title: "Test-Time Defense Against Adversarial Attacks via Stochastic Resonance of Latent Ensembles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.03224"
tags: ["测试时防御", "对抗攻击", "随机共振"]
---

# Test-Time Defense Against Adversarial Attacks via Stochastic Resonance of Latent Ensembles

利用随机共振对输入施加微小平移并聚合对齐特征，实现免训练跨架构测试时对抗防御。

[阅读原文](https://arxiv.org/abs/2510.03224)

## 内容

arXiv:2510.03224v2 Announce Type: replace-cross
Abstract: We propose a test-time defense mechanism against adversarial attacks: imperceptible image perturbations that significantly alter the predictions of a model. Unlike existing methods that rely on feature filtering or smoothing, which can lead to information loss, we propose to "combat noise with noise" by leveraging stochastic resonance to enhance robustness while minimizing information loss. Our approach introduces small translational perturbations to the input image, aligns the transformed feature embeddings, and aggregates them before mapping back to the original reference image. This can be expressed in a closed-form formula, which can be deployed on diverse existing network architectures without introducing additional network modules or fine-tuning for specific attack types. The resulting method is entirely training-free, architecture-agnostic, and attack-agnostic. Empirical results show state-of-the-art robustness on image classification and, for the first time, establish a generic test-time defense for dense prediction tasks, including stereo matching and optical flow, highlighting the method's versatility and practicality. Specifically, relative to clean (unperturbed) performance, our method recovers up to 68.1% of the accuracy loss on image classification, 71.9% on stereo matching, and 29.2% on optical flow under various types of adversarial attacks.
