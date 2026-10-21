---
title: "DriveVLA-M0: Failure-Aware Memory Augmentation for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.10413"
tags: ["DriveVLA-M0", "失败记忆", "VLA驾驶"]
---

# DriveVLA-M0: Failure-Aware Memory Augmentation for Autonomous Driving

提出带失败感知隐记忆的检索增强VLA模型DriveVLA-M0，测试时用LoRA做场景化纠错，NAVSIM上达94.1 PDMS。

[阅读原文](https://arxiv.org/abs/2608.10413)

## 内容

arXiv:2608.10413v2 Announce Type: replace
Abstract: Vision-Language-Action (VLA) models have recently emerged as a promising paradigm for end-to-end autonomous driving by enabling unified reasoning across perception, language, and planning. However, existing approaches lack mechanisms to exploit past failures or adapt to distribution shifts, causing the model to persistently underperform on similar scenarios where it has previously failed. In this paper, we propose DriveVLA-M0, a retrieval-augmented VLA with failure-aware latent memory. We construct a latent memory pool that stores failure cases along with their structure scene representations and expert trajectory labels, and design a dedicated Retrieve Model that decouples static road structure and dynamic agent interactions to enable structurally grounded retrieval. At inference time, retrieved cases are injected into the model via a lightweight decoupled LoRA-based test-time training (TTT) mechanism, allowing targeted and scenario-specific correction without modifying the backbone. Extensive experiments on NAVSIMv1 and NAVSIMv2 benchmark demonstrate that our approach consistently outperforms prior methods, achieving 94.1 PDMS on Navtest and 47.0 EPDMS on Navhard with only 26.44 ms TTT backward latency overhead. Furthermore, we show that DriveVLA-M0 scales effectively with additional memory, enabling training-free performance gains through memory expansion. The code is available at https://github.com/ZebinX/DriveVLA-M0.
