---
title: "ReflectMT: Internalizing Reflection for Efficient and High-Quality Machine Translation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.19144"
tags: ["ReflectMT", "机器翻译", "反思内化"]
---

# ReflectMT: Internalizing Reflection for Efficient and High-Quality Machine Translation

提出ReflectMT两阶段反思内化框架，WMT24 GRF 86.16超DeepSeek-R1且输出token少92%。

[阅读原文](https://arxiv.org/abs/2604.19144)

## 内容

arXiv:2604.19144v2 Announce Type: replace
Abstract: Recent years have witnessed growing interest in applying Large Reasoning Models (LRMs) to Machine Translation (MT). While most approaches adopt a 'pre-thinking' paradigm and benefit from explicit reasoning trajectories, they suffer from substantial inference cost and latency. To address these limitations, we propose ReflectMT, a two-stage reflection internalization framework for machine translation that employs a 'post-thinking' paradigm. Our approach develops the model's 'translate-reflect-refine' capability through reinforcement learning. In the first stage, we cultivate the model's capacity for high-quality reflection and refinement, thereby enhancing its semantic comprehension and task-specific knowledge. In the second stage, we train the model to internalize the knowledge acquired during reflection. On WMT24, ReflectMT achieves a GPT-4o-based GRF score of 86.16, outperforming DeepSeek-R1 (84.03) by 2.13 points, while using approximately 92% fewer output tokens. Independent automatic evaluation, a blinded human evaluation, and preliminary experiments on three additional translation directions provide further evidence for the framework's effectiveness.
