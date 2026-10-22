---
title: "Unlocking Spatial Grounding in Flow-Matching Models via SNR Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29581"
tags: ["SNR调优", "空间布局", "流匹配"]
---

# Unlocking Spatial Grounding in Flow-Matching Models via SNR Tuning

发现信噪比分布决定流匹配模型的空间定位能力，训练偏向高噪阶段使布局遵循率从25.9%升至80.8%。

[阅读原文](https://arxiv.org/abs/2610.29581)

## 内容

arXiv:2610.29581v1 Announce Type: new
Abstract: Despite the success of foundation models in image synthesis, achieving fine-grained spatial control remains a significant challenge, typically requiring auxiliary structural adapters or complex inference-time steering. While modern vision-language (VLM) text encoders possess the latent capacity to represent spatial coordinates, generative models often fail to leverage this information. We demonstrate that the signal-to-noise ratio (SNR) distribution is a critical determinant of spatial grounding in flow-matching models. Using a novel synthetic benchmark of geometric primitives, we isolate structural mechanics from textural complexity inherent in natural imagery and introduce a rigorous color-aware layout metric to quantify spatial fidelity. We show that training on a centered SNR distribution results in poor layout adherence (25.9%). Instead, we identify high-noise regimes as a "critical learning phase" for spatial grounding. Shifting the training focus toward these stages increases layout adherence to 80.8%, effectively reaching the 83.6% reconstruction ceiling of the underlying variational autoencoder. We find that the necessity for this shift scales with resolution and aspect ratio variance, and that the conservative noise schedules employed by models like FLUX.1 are insufficient for precise layout adherence. Finally, we show that these findings translate to real-world imagery via the COCO dataset (1.0 vs. 57.3 Average Precision), where state-of-the-art layout adherence is unlocked through distribution tuning alone, without architectural modifications.
