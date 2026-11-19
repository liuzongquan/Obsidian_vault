---
title: "RoughCut-Bench: A Benchmark for Automatic Video Rough-Cut with Large Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24098"
tags: ["RoughCut-Bench", "视频粗剪", "LVLM"]
---

# RoughCut-Bench: A Benchmark for Automatic Video Rough-Cut with Large Vision-Language Models

提出RoughCut-Bench，覆盖视觉与语音驱动的视频粗剪评估，并测试LVLM生成结构化剪辑计划的能力。

[阅读原文](https://arxiv.org/abs/2611.24098)

## 内容

arXiv:2611.24098v1 Announce Type: new
Abstract: Video rough-cut is a core stage in media production workflows, organizing raw media materials into an initial video cut. Despite recent advances in large vision-language models (LVLMs) for video-related tasks, automatic rough-cut remains underexplored, without a comprehensive benchmark for evaluation or mature workflows for producing executable cut plans. To address the evaluation gap, we introduce RoughCut-Bench, which covers two practical settings: (1) a visually driven setting over video cases, covering highlight detection and selection, source-video ordering, and adherence to user requirements when provided; and (2) a speech-driven setting over automatic speech recognition (ASR) transcripts, covering filler removal, expression deduplication, and low-value content trimming. Across these settings, the benchmark contains 101 visually driven cases, including 831 raw videos with 1,476 highlight annotations. It also includes 84 speech-driven cases, each consisting of an ASR transcript with annotated cleanup spans. The evaluation compares cut plans with these annotations in both settings and additionally uses a human-aligned agentic evaluator to assess rendered-cut quality in the visual setting. To apply LVLMs to automatic rough-cut, we further propose agentic workflows that guide them to produce structured cut plans from input materials. Experiments show that current LVLMs remain limited in producing expert-aligned cut plans. Our benchmark, code, and prompts are released at https://whalesong-zrs.github.io/RoughCut-Bench-Project-Page.
