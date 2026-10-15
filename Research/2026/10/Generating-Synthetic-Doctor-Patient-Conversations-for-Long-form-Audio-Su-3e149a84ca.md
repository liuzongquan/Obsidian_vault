---
title: "Generating Synthetic Doctor-Patient Conversations for Long-form Audio Summarization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.06138"
tags: ["医患对话", "长音频摘要", "合成数据"]
---

# Generating Synthetic Doctor-Patient Conversations for Long-form Audio Summarization

提出合成数据生成流程并发布8800段医患对话与1300小时音频，用于长上下文音频摘要训练与评测。

[阅读原文](https://arxiv.org/abs/2604.06138)

## 内容

arXiv:2604.06138v2 Announce Type: replace-cross
Abstract: Long-context audio reasoning is underserved in both training data and evaluation. Existing benchmarks target short-context tasks, and the open-ended generation tasks most relevant to long-context reasoning pose well-known challenges for automatic evaluation. We propose a synthetic data generation pipeline designed to serve both as a training resource and as a controlled evaluation environment, and instantiate it for first-visit doctor-patient conversations with SOAP note generation as the task. The pipeline has three stages, persona-driven dialogue generation, multi-speaker audio synthesis with overlap/pause modeling, room acoustics, and sound events, and LLM-based reference SOAP note production, built entirely on open-weight models. We release 8,800 synthetic conversations with 1.3k hours of corresponding audio and reference notes. Evaluating current open-weight systems, we find that cascaded approaches still substantially outperform end-to-end models.
