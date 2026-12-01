---
title: "TF-MoE-USS: Time-Frequency Mixture-of-Experts for Universal Sound Separation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39830"
tags: ["TF-MoE-USS", "声音分离", "混合专家"]
---

# TF-MoE-USS: Time-Frequency Mixture-of-Experts for Universal Sound Separation

时频混合专家模型用于通用声音分离，达到8.42 dB SDR且乘加计算量减少84.8%。

[阅读原文](https://arxiv.org/abs/2611.39830)

## 内容

arXiv:2611.39830v1 Announce Type: cross
Abstract: The acoustic diversity of universal sound separation (USS) calls for models that balance capacity and computational cost. We propose TF-MoE-USS with two complementary contributions. First, we extend TF-MoE from speech separation to USS, using its load-balanced time- and frequency-axis routing to expand model capacity with limited additional computation. Second, we introduce event-supervised mixture-level routing, which uses source-event labels to guide expert selection during training and complements acoustic routing with mixture-level semantic information. Both routing mechanisms use top-1 expert selection and require no labels or prompts at inference. Trained on 2,000 hours of source audio, TF-MoE-USS achieves 8.42 dB signal-to-distortion ratio (SDR), surpassing state-of-the-art models with 84.8\% fewer multiply-accumulate operations.
