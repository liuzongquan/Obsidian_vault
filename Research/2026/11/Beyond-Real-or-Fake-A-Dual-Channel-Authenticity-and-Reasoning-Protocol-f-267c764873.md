---
title: "Beyond Real or Fake: A Dual-Channel Authenticity and Reasoning Protocol for Photographic Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10908"
tags: ["2CAP", "图像取证", "双通道认证"]
---

# Beyond Real or Fake: A Dual-Channel Authenticity and Reasoning Protocol for Photographic Assessment

提出2CAP双通道真实性协议，联合相机指纹与语义一致性区分合成、篡改和AI修图并生成解释。

[阅读原文](https://arxiv.org/abs/2611.10908)

## 内容

arXiv:2611.10908v1 Announce Type: new
Abstract: Forensic verification has converged on a binary "real vs. fake" label that confates fully synthetic, tampered, and AI-retouched images despite their very different consequences. We argue that GenAI manipulations decompose along two complementary channels: a camera channel of sensor fingerprints (destroyed by neural processing), and a semantic channel of scene-level coherence (disrupted by content edits). Each manipulation type leaves a distinctive two-channel signature. We instantiate this taxonomy in 2CAP (2-Channel Authenticity Protocol), pairing a contrastively-trained camera encoder with a frozen semantic encoder to serve two applications on a shared backbone: (i) four-class authenticity classification via cross-attention fusion with learnable reliability weights; and (ii) evidence generation, where an authentic image serves as a reference for a query and the two encoders produce per-channel alignment scores together with a patch-level saliency map. These signals are supplied as privileged context to a frozen Vision-Language Model (VLM) through an Observe-Generate-Refine loop, yielding explanations with localization without forensic fine-tuning. On a multi-source benchmark, 2CAP attains the best classification performance, including strong retouching detection where existing methods fail, and improves explanation quality.
