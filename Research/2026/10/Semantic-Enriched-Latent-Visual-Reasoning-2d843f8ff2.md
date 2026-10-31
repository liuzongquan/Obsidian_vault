---
title: "Semantic-Enriched Latent Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19342"
tags: ["SLVR", "潜在视觉推理", "M-GRPO"]
---

# Semantic-Enriched Latent Visual Reasoning

提出SLVR两阶段框架，用属性级监督与多查询GRPO丰富潜在视觉推理语义。

[阅读原文](https://arxiv.org/abs/2605.19342)

## 内容

arXiv:2605.19342v3 Announce Type: replace
Abstract: Multimodal latent-space reasoning aims to replace explicit thinking with images by performing visual reasoning directly in a compact latent space. However, existing approaches largely rely on visual supervision and produce latent representations that lack sufficient semantic richness, limiting their ability to support diverse region-level reasoning tasks. In this work, we introduce Semantic-Enriched Latent Visual Reasoning (SLVR), a two-stage learning framework that enriches latent representations with attribute-level visual semantics and aligns them with diverse reasoning objectives. In the first stage, SLVR learns semantically enriched region-centric latents under fine-grained attribute supervision. In the second stage, we design Multi-query Group Relative Policy Optimization (M-GRPO) to align latent representations across multiple queries grounded in the same region. To support this framework, we construct SLV-Set, comprising approximately 400K region-level attribute annotations and 800K multi-query question answering samples, and introduce SV-QA, a benchmark that evaluates latent reasoning under semantic variation. Experiments demonstrate that SLVR improves the robustness and semantic consistency of latent visual reasoning compared to existing baselines.
