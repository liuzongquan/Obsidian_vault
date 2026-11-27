---
title: "LogToPersona: New Benchmark and Efficient Persona Prediction through Semantic Log Filtering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33510"
tags: ["LogToPersona", "人格推断", "日志过滤"]
---

# LogToPersona: New Benchmark and Efficient Persona Prediction through Semantic Log Filtering

LogToPersona发布1600对日志-人格基准，用语义日志过滤降低端侧推理内存最高39%。

[阅读原文](https://arxiv.org/abs/2611.33510)

## 内容

arXiv:2611.33510v1 Announce Type: new
Abstract: Detailed knowledge of a user's persona is valuable for personalizing generative AI models and agents, yet such details are difficult to obtain and change over time. We address the task of inferring persona attributes from a single day of mobile activity logs. No suitable publicly available benchmark exists for this task, so we introduce a synthetic benchmark of 1,600 persona-log pairs. We target on-device inference so that raw logs never leave the phone, which makes memory rather than speed the limiting constraint: a day of activity yields roughly 30K tokens, whose key-value cache alone exceeds the INT4 weights of a 4B-parameter model. We therefore propose a log filtering method that retains only behaviorally distinct entries. Filtering reduces the memory footprint by up to 39% across nine models from four families and more than halves prefill time, while maintaining or improving prediction quality. For Qwen3-4B it removes 2.5GB, bringing the model from well beyond a realistic per-process budget to a manageable one. Within our benchmark, these results indicate that preserving diverse behavioral events matters more for persona prediction than retaining every semantically similar log entry.
