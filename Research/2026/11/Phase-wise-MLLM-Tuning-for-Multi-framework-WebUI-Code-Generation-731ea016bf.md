---
title: "Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01692"
tags: ["WebUI生成", "多框架", "分阶段微调"]
---

# Phase-wise MLLM Tuning for Multi-framework WebUI Code Generation

提出分阶段MLLM微调方法，用框架异质性与兼容性信号分组训练，减少React/Vue/Angular代码生成负迁移。

[阅读原文](https://arxiv.org/abs/2611.01692)

## 内容

arXiv:2611.01692v1 Announce Type: cross
Abstract: Multimodal large language models (MLLMs) achieve strong performance in translating WebUI screenshots into HTML/CSS. However, when they faced multiple frameworks (React/Vue/Angular), they often suffer from negative transfer that leads to compilation failures. These failures commonly stem from mixing framework specific syntax and violating framework constraints. This paper studies supervised fine-tuning for multi-framework WebUI code generation and proposes a phase-wise MLLM tuning method driven by compatibility and heterogeneity signals across frameworks. We first apply a normalization mapping that preserves each framework's native syntax while suppressing noise from variable naming and literal content. We then estimate cross framework heterogeneity and compatibility offline, and automatically derive training groups and their ordering by maximizing a phased objective. Finally, we perform phase-wise adapter tuning to reduce cross framework interference. Experiments on multiple benchmarks show that our proposed method improves both generation quality and compilation success rate compared with baselines.
