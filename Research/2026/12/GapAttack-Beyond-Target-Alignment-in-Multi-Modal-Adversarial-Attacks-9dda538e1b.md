---
title: "GapAttack: Beyond Target Alignment in Multi-Modal Adversarial Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39045"
tags: ["GapAttack", "多模态攻击", "模态几何"]
---

# GapAttack: Beyond Target Alignment in Multi-Modal Adversarial Attacks

提出GapAttack，沿图像与文本嵌入质心定义的模态轴联合优化对齐与对抗嵌入，字幕攻击最多提升9.2个百分点。

[阅读原文](https://arxiv.org/abs/2611.39045)

## 内容

arXiv:2611.39045v1 Announce Type: cross
Abstract: Multi-modal encoders expose diverse downstream tasks to a shared adversarial attack surface. Existing embedding attacks emphasize target alignment, yet we show that stronger alignment does not necessarily improve downstream attack success. We investigate the role of modality geometry and propose GapAttack, which jointly optimizes target alignment and adversarial embedding placement along a modality axis defined by image and text embedding centroids. Across multiple datasets, encoders, and downstream tasks, GapAttack outperforms baselines by up to 9.2 percentage points in caption generation while maintaining near-perfect targeted classification success. These findings highlight the importance of accounting for modality geometry when attacking shared multi-modal representations.
