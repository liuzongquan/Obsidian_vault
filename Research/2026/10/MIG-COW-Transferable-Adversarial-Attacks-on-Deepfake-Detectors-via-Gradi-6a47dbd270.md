---
title: "MIG-COW: Transferable Adversarial Attacks on Deepfake Detectors via Gradient Decomposition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30914"
tags: ["MIG-COW", "对抗攻击", "深度伪造检测"]
---

# MIG-COW: Transferable Adversarial Attacks on Deepfake Detectors via Gradient Decomposition

提出MIG-COW攻击框架，融合动量梯度与共识正交分解，在AADD-2025白盒攻击成功率达99.96%，但黑盒迁移仅7.16%。

[阅读原文](https://arxiv.org/abs/2610.30914)

## 内容

arXiv:2610.30914v1 Announce Type: cross
Abstract: Despite recent advances, deepfake detectors remain vulnerable to adversarial examples, particularly in diverse, real-world settings. We propose MIG-COW, a novel adversarial attack framework that generates highly generalizable and visually imperceptible adversarial examples. By combining momentum-integrated gradients with a consensus-orthogonal decomposition, MIG-COW captures both shared and model-specific vulnerabilities across heterogeneous CNN and ViT detectors. On the AADD-2025 Challenge benchmarks, MIG-COW achieves a 99.96% white-box attack success rate (ASR) with high perceptual similarity (SSIM), significantly outperforming existing baselines. However, its limited 7.16% ASR against official black-box targets - despite achieving the best overall score - highlights the ongoing challenge of transferability. We also demonstrate that incorporating low-performing but diverse models in the ensemble can degrade attack effectiveness, underscoring the need for careful surrogate model selection in real-world adversarial settings.
