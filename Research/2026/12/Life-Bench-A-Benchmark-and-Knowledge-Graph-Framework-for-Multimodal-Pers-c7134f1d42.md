---
title: "Life-Bench: A Benchmark and Knowledge Graph Framework for Multimodal Personalization Beyond Concept Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.19001"
tags: ["Life-Bench", "多模态个性化", "LifeGraph"]
---

# Life-Bench: A Benchmark and Knowledge Graph Framework for Multimodal Personalization Beyond Concept Recognition

发布1.18万问答的多模态个人生活史基准，聚合推理任务准确率低于0.40。

[阅读原文](https://arxiv.org/abs/2602.19001)

## 内容

arXiv:2602.19001v3 Announce Type: replace-cross
Abstract: As large language models increasingly power personal assistants, users expect them to reason over multimodal life histories, from recognizing people to understanding events to aggregating patterns, yet existing benchmarks primarily target concept-level recognition. We introduce Life-Bench, a fully synthetic, human-verified multimodal benchmark of over 11,800 question-answer pairs across 10 tasks, organized by required evidence scope: concept identification, event understanding, and aggregated reasoning. Its photo-centric personal histories show comparable embedding statistics to real user accounts. The interconnected structure of personal data invites graph-based solutions; we propose LifeGraph, a personal knowledge graph framework for structured retrieval with on-demand access to source visual evidence, showing particular promise on event and aggregated tasks. Systematic evaluation of four retrieval paradigms on Life-Bench shows that accuracy degrades sharply with evidence scope, falling below 0.40 on aggregated tasks, and no single paradigm dominates across categories. Performance beyond concept recognition remains modest across evaluated methods, establishing personalization over multimodal histories as an open challenge and Life-Bench as a testbed for future progress. Benchmark and code: https://github.com/google-deepmind/life-bench
