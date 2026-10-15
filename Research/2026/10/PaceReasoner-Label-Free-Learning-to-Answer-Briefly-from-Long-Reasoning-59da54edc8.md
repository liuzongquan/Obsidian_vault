---
title: "PaceReasoner: Label-Free Learning to Answer Briefly from Long Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17900"
tags: ["PaceReasoner", "免标注", "短推理"]
---

# PaceReasoner: Label-Free Learning to Answer Briefly from Long Reasoning

提出无标注测试时强化学习框架PaceReasoner，平均短模式准确率提升7.4-13.5点，每答少于25个推理token。

[阅读原文](https://arxiv.org/abs/2610.17900)

## 内容

arXiv:2610.17900v1 Announce Type: new
Abstract: Extended chain-of-thought reasoning improves problem-solving performance but increases inference cost and latency, motivating more accurate answers with shorter reasoning. We introduce PaceReasoner, a label-free test-time reinforcement learning framework that uses a model's LONG responses to improve its SHORT-mode accuracy. Both modes share a trainable policy, creating a need for reliable supervision, sufficient SHORT training samples, and continued LONG responses to guide learning. PaceReasoner combines all-response and LONG-only answer consensus through progressive, confidence-weighted supervision. A behavior reward gradually shifts from encouraging SHORT exploration to rewarding agreement with LONG answers, while a ratio controller regulates the balance between modes. Across three model backbones and four benchmarks, PaceReasoner improves average SHORT accuracy over the baselines by 7.4--13.5 percentage points, with fewer than 25 reasoning tokens per response on average. Ablations support the key components, and cross-dataset results demonstrate transfer beyond the adaptation set.
