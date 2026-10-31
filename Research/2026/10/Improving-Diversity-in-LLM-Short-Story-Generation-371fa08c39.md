---
title: "Improving Diversity in LLM Short Story Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06729"
tags: ["DivLM", "短篇故事", "多样性"]
---

# Improving Diversity in LLM Short Story Generation

提出DivLM两阶段后训练框架，用复合奖励强化叙事多样性，两个模型族上多样性指标平均提升超9%且保持质量。

[阅读原文](https://arxiv.org/abs/2610.06729)

## 内容

arXiv:2610.06729v3 Announce Type: replace
Abstract: Large language models (LLMs) can generate accurate responses, but these are void of diversity. We attempt to address this for the task of creative short story generation. Drawing on established writing conventions and known LLM limitations, we target variation in genre, tone, style, and named entities. To promote diversity across these dimensions, we introduce DivLM, an LLM post-training framework consisting of two phases. First, we perform continued pre-training on a creative writing corpus and restore instruction-following capabilities using weight residuals. We then apply reinforcement learning with a custom, composite reward function that jointly maximizes diversity across the targeted narrative dimensions while maintaining response quality. Our empirical results on two LLM families show that DivLM increases diversity metrics by more than 9% on average compared to alternative approaches, while preserving instruction following, overall response quality, and similarity to human outputs.
