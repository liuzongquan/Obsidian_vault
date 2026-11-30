---
title: "Isolating Perception for Multi-View Planning under Occlusion-Induced Partial Observability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19179"
tags: ["BW-PO", "VLM感知", "多视角规划"]
---

# Isolating Perception for Multi-View Planning under Occlusion-Induced Partial Observability

提出BW-PO部分可观测基准，并采用VLM-as-perceiver仅做局部感知、由外部求解器融合跨视角证据，Gemma-4-31B成功率由1%升至97%。

[阅读原文](https://arxiv.org/abs/2611.19179)

## 内容

arXiv:2611.19179v2 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) are beginning to saturate visual planning benchmarks, yet they fail to resolve depth ambiguity and degrade sharply with problem size under occlusion-induced partial observability (PO). We introduce BW-PO based on the Blocksworld domain, a controlled benchmark that reduces existing VLM planners and formalizers to near-zero performance, and propose VLM-as-perceiver, a paradigm that narrows the VLM's role to local perception while delegating cross-view evidence fusion and plan generation to external solvers. Across model-specific challenging subsets of BW-PO, this raises plan success from 1% to 97% for Gemma-4-31B, 0% to 95% for Qwen3.5-122B-A10B, and 3% to 84% for Gemini-3.1-Pro. Separating local visual extraction from cross-view evidence fusion exposes two bottlenecks that are otherwise entangled: fusion under depth ambiguity, and completeness of visual extraction under scene density.
