---
title: "Frequency Routing and Identity Conditioning for Thermal-to-Visible Face Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17859"
tags: ["热红外人脸", "频率路由", "身份条件"]
---

# Frequency Routing and Identity Conditioning for Thermal-to-Visible Face Translation

提出FreqID-Control参数高效框架，通过频率路由LoRA与共享身份条件实现热红外人脸转可见光。

[阅读原文](https://arxiv.org/abs/2610.17859)

## 内容

arXiv:2610.17859v1 Announce Type: new
Abstract: Thermal-to-visible (T2V) face translation has important applications in nighttime biometric recognition, low-light surveillance, and human interpretation of thermal observations. The task remains challenging because thermal images do not directly record visible appearance, while the cross-spectral cues useful for reconstruction vary across frequency components and semantic roles. Existing spatially conditioned models tend to process these cues through a homogeneous adaptation path and do not explicitly separate local structure from global identity. We propose FreqID-Control, a parameter-efficient framework that organizes thermal guidance according to spectral reliability and semantic role while preserving the pretrained generative prior. It combines frequency-routed low-rank adaptation, which allocates separate transformation subspaces to low-frequency structure and high-frequency detail, with shared cross-spectral identity conditioning, which supplies compact global identity tokens independently of spatial thermal tokens. A controlled analysis on MCXFace and SpeakingFaces provides the empirical basis for this design, revealing stable low-frequency correspondence and edge-localized detail correspondence. Experiments on both datasets demonstrate strong image fidelity and biometric identity preservation, while controlled ablations on MCXFace confirm the complementary contributions of frequency routing and shared identity conditioning.
