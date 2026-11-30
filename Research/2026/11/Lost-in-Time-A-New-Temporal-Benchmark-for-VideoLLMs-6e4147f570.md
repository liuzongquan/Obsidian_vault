---
title: "Lost in Time: A New Temporal Benchmark for VideoLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.07752"
tags: ["TVBench", "视频时序推理", "VideoLLM"]
---

# Lost in Time: A New Temporal Benchmark for VideoLLMs

指出现有视频基准可绕过时序推理，提出TVBench多选题基准并报告35个模型的全面评测结果。

[阅读原文](https://arxiv.org/abs/2410.07752)

## 内容

arXiv:2410.07752v4 Announce Type: replace
Abstract: Large language models have demonstrated impressive performance when integrated with vision models even enabling video understanding. However, evaluating video models presents its own unique challenges, for which several benchmarks have been proposed. In this paper, we show that the currently most used video-language benchmarks can be solved without requiring much temporal reasoning. We identified three main issues in existing datasets: (i) static information from single frames is often sufficient to solve the tasks (ii) the text of the questions and candidate answers is overly informative, allowing models to answer correctly without relying on any visual input (iii) world knowledge alone can answer many of the questions, making the benchmarks a test of knowledge replication rather than video reasoning. In addition, we found that open-ended question-answering benchmarks for video understanding suffer from similar issues while the automatic evaluation process with LLMs is unreliable, making it an unsuitable alternative. As a solution, we propose TVBench, a novel open-source video multiple-choice question-answering benchmark, and demonstrate through extensive evaluations that it requires a high level of temporal understanding. Surprisingly, we find that most recent state-of-the-art video-language models perform similarly to random performance on TVBench, with only a few models such as Qwen2-VL, and Tarsier clearly surpassing this baseline. November 2026 update: We add 59 full evaluations across 35 models and report both task-macro and question-micro accuracy alongside published results. With thinking enabled, task-macro accuracy reaches 87.35% for Gemini 4 Carbon and 79.09% for Qwen3.8-Flash-Next.
