---
title: "ScaleWorld: High-Resolution World Generation through Shared Prediction and Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26615"
tags: ["ScaleWorld", "世界模型", "TA-OPD"]
---

# ScaleWorld: High-Resolution World Generation through Shared Prediction and Refinement

提出ScaleWorld共享骨干因果视频模型，在同一网络内完成低分辨率世界预测与高分辨率细化。

[阅读原文](https://arxiv.org/abs/2611.26615)

## 内容

arXiv:2611.26615v1 Announce Type: new
Abstract: High-resolution generation enables video world models to render fine-grained scene structures and textures, but directly generating high-resolution video incurs substantial computational and memory costs. We present ScaleWorld, a causal video model that unifies low-resolution world prediction and high-resolution refinement within a single shared backbone. By refining its own predictions, ScaleWorld produces high-resolution world videos without requiring a separate refinement model. For each video chunk, the shared backbone first completes a low-resolution prediction and then performs one-step high-resolution refinement conditioned on that prediction. To support efficient streaming generation, we maintain separate causal states with a long low-resolution history for prediction and a short high-resolution history for refinement. To address task interference during distillation, we separate specialist optimization from capability consolidation and introduce task-asymmetric on-policy distillation (TA-OPD). This procedure transfers prediction and refinement behaviors from specialized teachers into a shared student through local velocity matching under their respective sampling and history policies. {Extensive experiments demonstrate that ScaleWorld achieves high-quality world generation with improved computational and memory efficiency.
