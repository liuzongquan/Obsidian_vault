---
title: "Isolating Perception for Multi-View Planning under Occlusion-Induced Partial Observability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19179"
tags: ["VLM", "多视图规划", "BW-PO"]
---

# Isolating Perception for Multi-View Planning under Occlusion-Induced Partial Observability

论文提出VLM-as-perceiver，将多视图规划中的感知交给VLM、证据协调与规划交给外部求解器，BW-PO成功率大幅提升。

[阅读原文](https://arxiv.org/abs/2611.19179)

## 内容

arXiv:2611.19179v1 Announce Type: new
Abstract: Vision-language models (VLMs) are beginning to saturate visual planning benchmarks, yet they fail to resolve depth ambiguity and degrade sharply with problem size under occlusion-induced partial observability (PO). We introduce BW-PO based on the Blocksworld domain, a controlled benchmark that reduces existing VLM planners and formalizers to near-zero performance, and propose VLM-as-perceiver, a paradigm that narrows the VLM's role to local perception while delegating cross-view evidence reconciliation and plan generation to external solvers. Across model-specific challenging subsets of BW-PO, this raises plan success from 1% to 97% for Gemma-4-31B, 0% to 95% for Qwen3.5-122B-A10B, and 3% to 84% for Gemini-3.1-Pro. Isolating perception in this way separates two bottlenecks that are otherwise entangled: reconciliation under depth ambiguity, and completeness of visual extraction under scene density.
