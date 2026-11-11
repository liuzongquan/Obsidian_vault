---
title: "Reasoning-Aware Relational Representation Learning for Open-Vocabulary Scene Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13496"
tags: ["RaRe", "场景图生成", "开放词汇"]
---

# Reasoning-Aware Relational Representation Learning for Open-Vocabulary Scene Graph Generation

RaRe将MLLM思维链转化为结构化关系嵌入，提升开放词汇场景图生成的类别均衡识别。

[阅读原文](https://arxiv.org/abs/2611.13496)

## 内容

arXiv:2611.13496v1 Announce Type: cross
Abstract: Open-Vocabulary Scene Graph Generation (OV-SGG) requires models to recognize visual relationships beyond the training vocabulary, yet existing methods often rely on dataset-specific object--predicate co-occurrence patterns. Under long-tailed distributions and noisy object localization, such reliance leads to biased, entangled relation representations, limiting both rare-relation recognition and generalization to unseen predicates. To address these challenges, we propose RaRe, a reasoning-aware relational representation learning framework that transforms MLLM-generated chain-of-thought (CoT) rationales into structured relation embeddings. Rather than using CoT only as an intermediate reasoning trace for final prediction, RaRe directly optimizes the rationale-derived representation space to improve inter-relation discriminability. Specifically, RaRe first aligns rationale embeddings with textualized relation descriptions through self-supervised contrastive learning, and then refines rationale generation with a specificity-oriented reinforcement learning objective that encourages semantically object-pair-specific relational evidence. Experiments on VG150 and PSG demonstrate improved category-balanced recognition over existing baselines, while the additional gains from learning vary across datasets and proposal settings. Code available at: https://artanic30.github.io/project\_pages/RaRe.
