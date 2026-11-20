---
title: "Support-Guided Triadic Decoding for Hallucination Mitigation in Multimodal Dialogue with LVLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25535"
tags: ["SGTD", "多模态对话", "幻觉抑制"]
---

# Support-Guided Triadic Decoding for Hallucination Mitigation in Multimodal Dialogue with LVLMs

提出支持引导三元解码SGTD，选择性抑制不可靠对话历史影响，在多模态多轮对话中降低幻觉。

[阅读原文](https://arxiv.org/abs/2611.25535)

## 内容

arXiv:2611.25535v1 Announce Type: new
Abstract: In multimodal multi-turn dialogue, dialogue history plays a dual role: reliable responses provide useful context for subsequent turns, whereas hallucinated responses can propagate errors across turns. Existing training-free methods globally adjust the effect of dialogue history on generation, making it difficult to suppress misleading information without weakening useful context. To address this trade-off, we introduce Support-Guided Triadic Decoding (SGTD), a training-free framework that selectively controls the influence of unreliable history and fuses complementary predictions during decoding. Specifically, Historical Answer Support Estimation measures the visual support of historical responses against type-matched alternatives and identifies low-support content that may mislead later generation. Support-Targeted Attention Intervention then weakens the influence of this content while preserving the surrounding dialogue, producing a support-refined prediction. Triadic Decoding combines this prediction with the full-history prediction and answer-free visual evidence, while the Support-Adaptive Plausibility Constraint filters implausible tokens using visual agreement and historical support. Experiments on MMHalSnowball and VisDiaHalBench across representative LVLMs show that SGTD consistently achieves the highest accuracy under hallucinated histories while preserving the benefits of factual context.
