---
title: "LaVPR: Benchmarking Language and Vision for Place Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.03253"
tags: ["LaVPR", "视觉定位识别", "语言描述"]
---

# LaVPR: Benchmarking Language and Vision for Place Recognition

发布带65万余条自然语言描述的地点识别基准LaVPR，验证语言描述可显著提升视觉退化条件下的定位鲁棒性。

[阅读原文](https://arxiv.org/abs/2602.03253)

## 内容

arXiv:2602.03253v3 Announce Type: replace
Abstract: Visual Place Recognition (VPR) often fails under extreme environmental changes and perceptual aliasing. Beyond these limitations, standard systems cannot perform 'blind' localization from verbal descriptions alone, a capability critical for applications such as emergency response. To address these challenges, we introduce LaVPR, a large-scale benchmark that extends existing VPR datasets with over 650,000 rich natural-language descriptions. Using LaVPR, we investigate two paradigms: Multi-Modal Fusion for enhanced robustness and Cross-Modal Retrieval for language-based localization. Our results show that language descriptions yield consistent gains in visually degraded conditions, with the most significant impact on smaller backbones. Notably, adding language allows compact models to rival the performance of much larger vision-only architectures. For cross-modal retrieval, we establish a baseline using Low-Rank Adaptation (LoRA) and Multi-Similarity loss, which substantially outperforms standard contrastive methods across vision-language models. Ultimately, LaVPR enables a new class of localization systems that are both resilient to real-world stochasticity and practical for resource-constrained deployment. Our dataset and code are available at https://github.com/oferidan1/LaVPR
