---
title: "ICE: One Input Corrector for Many Frozen Models Across Unseen Domains"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05649"
tags: ["ICE", "输入校正器", "超声分割"]
---

# ICE: One Input Corrector for Many Frozen Models Across Unseen Domains

提出ICE输入校正器，为多个冻结分割模型共享域移校正，超声104组合中102个Dice提升。

[阅读原文](https://arxiv.org/abs/2612.05649)

## 内容

arXiv:2612.05649v1 Announce Type: new
Abstract: Segmentation models often degrade under imaging shifts in unseen domains, yet requiring each predictor to absorb these shifts through its own parameters or internal representations ties robustness to individual weights. Rather than adapting every deployed model separately, decoupling imaging-shift adaptation into the shared input space allows multiple frozen experts to reuse one structure-preserving correction without overfitting to a single architecture. We introduce ICE, an Input Corrector for frozEn segmenters trained on source-domain data with feedback from a small set of heterogeneous frozen representative experts. ICE first corrects shifted inputs against a fixed primary-source reference under structure-preserving constraints. It then calibrates a shared decoder and per-image blending gate using source pixel annotations and multi-objective gradient coordination across the representative experts. At inference, each image or video frame is corrected once without target-domain optimization and passed directly into the native pipelines of unseen frozen experts. For cardiac, breast, and thyroid ultrasound, separately trained correctors improve Dice in 102 of 104 external combinations across held-out architectures including CNNs, Transformers, state-space models, and video networks, with mean gains of 5.79 to 20.34 percentage points. On natural-image salient object detection (SOD), the framework improves maxF in 30 of 32 external combinations across eight held-out configurations, with a mean gain of 1.17 percentage points.
