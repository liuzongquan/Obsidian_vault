---
title: "PhysLoop: Harnessing LLMs' Physics Awareness for Self-Improving Video Generation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.16748"
tags: ["PhysLoop", "物理一致性", "视频生成"]
---

# PhysLoop: Harnessing LLMs' Physics Awareness for Self-Improving Video Generation Models

PhysLoop用LLM引导视频生成、筛选与修复，开源10万条视频及两个评测集。

[阅读原文](https://arxiv.org/abs/2611.16748)

## 内容

arXiv:2611.16748v2 Announce Type: replace
Abstract: Video generation models produce visually realistic videos but still struggle with physical dynamics and causal consistency. Learning from generated videos requires fine-grained physical supervision, yet reliable quality judgments, correction pairs, and controlled variations are difficult to obtain. Large language models (LLMs) possess physical knowledge, but struggle to reliably guide video generation models in producing their training videos. We present PhysLoop, a unified harness designed to support physically grounded self-improvement in video generation models. The harness guides and constrains LLMs throughout video generation, selection, and correction, distilling their physical knowledge into physically consistent videos. The framework supports controllable training-data construction and inference-time video repair. By identifying and correcting failures, PhysLoop marks a key milestone toward recursive self-improvement (RSI) in video generation models with limited human intervention. We release 100K videos spanning diverse, realistic indoor and outdoor scenes, along with generation tools and two evaluation datasets: PhysLoop-Gen and PhysLoop-Repair. We evaluate controllable generation and localized repair on these datasets, respectively, and assess physical behavior on the external Physics-IQ Verified benchmark.
