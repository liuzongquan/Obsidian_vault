---
title: "Kelix Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.09843"
tags: ["Kelix", "离散视觉token", "统一模型"]
---

# Kelix Technical Report

提出Kelix全离散自回归统一模型，缩小离散与连续视觉表征在理解任务上的差距。

[阅读原文](https://arxiv.org/abs/2602.09843)

## 内容

arXiv:2602.09843v4 Announce Type: replace
Abstract: Autoregressive large language models (LLMs) scale well by expressing diverse tasks as sequences of discrete natural-language tokens and training with next-token prediction, which unifies comprehension and generation under self-supervision. Extending this paradigm to multimodal data requires a shared, discrete representation across modalities. However, most vision-language models (VLMs) still rely on a hybrid interface: discrete text tokens paired with continuous Vision Transformer (ViT) features. Because supervision is largely text-driven, these models are often biased toward understanding and cannot fully leverage large-scale self-supervised learning on non-text data. Recent work has explored discrete visual tokenization to enable fully autoregressive multimodal modeling, showing promising progress toward unified understanding and generation. Yet existing discrete vision tokens frequently lose information due to limited code capacity, resulting in noticeably weaker understanding than continuous-feature VLMs. We present Kelix, a fully discrete autoregressive unified model that closes the understanding gap between discrete and continuous visual representations.
