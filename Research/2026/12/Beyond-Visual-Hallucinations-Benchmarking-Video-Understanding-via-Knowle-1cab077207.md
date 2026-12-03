---
title: "Beyond Visual Hallucinations: Benchmarking Video Understanding via Knowledge Conflicts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03202"
tags: ["VIKON", "视频理解", "知识冲突"]
---

# Beyond Visual Hallucinations: Benchmarking Video Understanding via Knowledge Conflicts

构建VIKON基准，用知识冲突反事实视频评估Video-LLM真实视觉理解。

[阅读原文](https://arxiv.org/abs/2612.03202)

## 内容

arXiv:2612.03202v1 Announce Type: cross
Abstract: Video understanding is a fundamental capability of video large language models (Video-LLMs), yet existing benchmarks largely rely on videos consistent with real-world knowledge, making it difficult to distinguish genuine visual understanding from reliance on memorized knowledge. Recent efforts have explored counterfactual videos to stress-test model generalization, but often introduce hallucinated content that compromises video quality and question answerability. In contrast, we propose constructing counterfactual videos through knowledge conflicts, which allow us to introduce deviations from real-world knowledge without requiring visually implausible or hallucinated details. To this end, we introduce VIKON, a benchmark for evaluating video understanding under conflicts between visual evidence and prior world knowledge. VIKON comprises 467 question-answer pairs across 212 unique cases spanning four categories: commonsense, stories, science, and algorithms. Extensive human evaluations validate the quality of VIKON while revealing that over 35% of videos examined from prior benchmarks exhibit issues affecting answerability. Benchmarking 13 state-of-the-art Video-LLMs reveals a substantial gap of over 30 percentage absolute points between the strongest models and human performance. Further analysis reveals a strong tendency for models to favor parametric knowledge over conflicting visual evidence, with failures persisting even when videos are replaced by textual descriptions. We further show that reasoning and world-model-based training improve performance, and propose a simple contrastive decoding method that suppresses text-only priors, consistently outperforming existing decoding approaches across three models.
