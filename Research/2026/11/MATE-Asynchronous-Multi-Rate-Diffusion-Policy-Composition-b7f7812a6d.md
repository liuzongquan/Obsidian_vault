---
title: "MATE: Asynchronous Multi-Rate Diffusion Policy Composition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.17257"
tags: ["LAG-Fusion", "扩散策略", "多速率融合"]
---

# MATE: Asynchronous Multi-Rate Diffusion Policy Composition

提出LAG-Fusion延迟感知引导融合，使视觉与力策略按原生速率异步组合，提升接触丰富操作响应。

[阅读原文](https://arxiv.org/abs/2607.17257)

## 内容

arXiv:2607.17257v2 Announce Type: replace-cross
Abstract: Diffusion policies have shown strong potential for robotic imitation learning, and recent extensions incorporate additional modalities to improve manipulation performance. However, these modalities often differ not only in information content but also in sensing rates and inference latencies. Existing multimodal diffusion policies typically rely on synchronous fusion or manually designed multi-frequency architectures, which either slow down high-frequency feedback or limit extensibility to new modality combinations. We propose LAG-Fusion, a latency-aware guidance fusion framework for asynchronous multimodal diffusion policy composition. LAG-Fusion allows modality-specific policies to operate at their native inference rates and contribute denoising guidance whenever available. To make asynchronous composition consistent, we derive a reference-frame rebasing rule for diffusion variables under relative action representations, enabling delayed guidance to be aligned before fusion. We instantiate LAG-Fusion in contact-rich manipulation by composing a low-frequency vision policy with a high-frequency force policy. Experiments under heterogeneous modality latencies show that LAG-Fusion improves policy responsiveness and task performance over synchronous fusion and specially designed force-aware baselines.
