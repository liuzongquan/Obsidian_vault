---
title: "Batch-of-Thought: Cross-Instance Learning for Enhanced LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.02950"
tags: ["BoT", "跨实例学习", "降本61%"]
---

# Batch-of-Thought: Cross-Instance Learning for Enhanced LLM Reasoning

提出免训练BoT方法联合处理相关查询，在多智能体反思架构下六基准准确率与置信校准提升，推理成本最多降61%。

[阅读原文](https://arxiv.org/abs/2601.02950)

## 内容

arXiv:2601.02950v4 Announce Type: replace
Abstract: Current Large Language Model reasoning systems process queries independently, discarding valuable cross-instance signals such as shared reasoning patterns and consistency constraints. We introduce Batch-of-Thought (BoT), a training-free method that processes related queries jointly to enable cross-instance learning. By performing comparative analysis across queries, BoT identifies high-quality reasoning templates, detects errors through consistency checks, and amortizes computational costs. We instantiate BoT within a multi-agent reflection architecture (BoT-R), where a Reflector performs joint evaluation to unlock mutual information gain unavailable in isolated processing. Experiments across three model families and six benchmarks demonstrate that BoT-R consistently improves accuracy and confidence calibration while reducing inference costs by up to 61%. Our theoretical and experimental analysis reveals when and why batch-aware reasoning benefits LLM systems. Our code is available at https://github.com/xuanyang19/BoT.
