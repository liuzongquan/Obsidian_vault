---
title: "Moment-Video: Diagnosing Temporal Fidelity of Video MLLMs on Momentary Visual Events"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02522"
tags: ["Moment-Video", "视频MLLM", "时序保真"]
---

# Moment-Video: Diagnosing Temporal Fidelity of Video MLLMs on Momentary Visual Events

发布Moment-Video基准，用1000个视频问答评估瞬时事件理解，最佳模型Seed-2.0-Pro仅39.6%准确率。

[阅读原文](https://arxiv.org/abs/2606.02522)

## 内容

arXiv:2606.02522v3 Announce Type: replace-cross
Abstract: Video multimodal large language models (MLLMs) have made rapid progress in general and long-form video understanding, yet their ability to capture and use brief, answer-critical visual evidence remains underexplored. Momentary actions or state transitions may determine an answer while occupying only a small fraction of the video. Performance on broad video understanding tasks alone does not establish whether models can reliably identify and use this temporally localized evidence. We introduce Moment-Video, a benchmark for evaluating temporal fidelity through momentary visual event understanding. Questions are constructed around visually observable events or event sequences, requiring models to notice, count, describe, or reason about transient evidence. The benchmark contains 1,000 human-verified video-QA pairs across seven domains and 25 subcategories, covering four tasks: Temporal Occurrence, Temporal Counting, Action Description, and Temporal Reasoning. We evaluate 34 proprietary and open-source MLLMs. Under the main evaluation settings, the best-performing model, Seed-2.0-Pro, achieves 39.6% overall accuracy, while most open-source models remain below 25%. Diagnostic analyses show that denser frame sampling improves some models, but substantial errors persist in an audited subset even when human review judges the sampled visual evidence sufficient to answer. Performance also declines on longer videos, suggesting additional temporal-localization challenges. By exposing these limitations, Moment-Video provides a diagnostic benchmark to guide the evaluation and development of video MLLMs that more reliably understand brief, answer-critical visual events.
