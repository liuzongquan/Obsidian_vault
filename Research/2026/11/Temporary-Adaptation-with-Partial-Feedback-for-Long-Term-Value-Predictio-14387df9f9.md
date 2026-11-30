---
title: "Temporary Adaptation with Partial Feedback for Long-Term Value Prediction in Live Streaming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34981"
tags: ["DELTA", "长期价值", "直播推荐"]
---

# Temporary Adaptation with Partial Feedback for Long-Term Value Prediction in Live Streaming

提出DELTA，用部分反馈生成伪长期价值标签并分离临时适配，提升直播推荐LTV预测。

[阅读原文](https://arxiv.org/abs/2611.34981)

## 内容

arXiv:2611.34981v1 Announce Type: cross
Abstract: In live-streaming recommendation, users repeatedly interact with the same authors, making user-author long-term value (LTV) prediction important for sustained engagement. However, LTV labels become mature only after a fixed observation window. Models trained only on mature labels face a supervision lag: they serve current requests using supervision from older interactions, limiting their ability to adapt to recent distribution shifts. Recent immature samples provide partial feedback that can help reduce this lag. Existing methods either jointly model partial feedback and LTV targets or generate pseudo LTV labels for training. However, joint modeling may introduce conflicting gradients between objectives, while retaining pseudo-label updates can cause estimation errors to accumulate. We propose DELTA, a framework that uses partial feedback to generate pseudo LTV labels for adaptation on recent samples and decouples this temporary adaptation from persistent learning on mature true labels. Specifically, we train a privileged pseudo-labeler (PPL) that uses partial feedback as privileged information to generate pseudo LTV labels for recent samples, providing supervision for adaptation. DELTA maintains a base model trained only on mature true labels. Before each serving period, DELTA updates the base model on newly matured samples, then creates a copy of the base model and adapts the copy on recent pseudo-labeled samples. The adapted copy is deployed and discarded after serving, while the base model is retained for subsequent training. This separation prevents pseudo-label errors from accumulating in the base model and removes the need to correct these updates later. Experiments on real-world datasets demonstrate that DELTA consistently improves LTV prediction performance and support separating temporary adaptation from persistent learning.
