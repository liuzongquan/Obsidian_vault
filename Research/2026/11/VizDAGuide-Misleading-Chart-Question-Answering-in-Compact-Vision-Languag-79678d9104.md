---
title: "VizDAGuide: Misleading Chart Question Answering in Compact Vision Language Models via DAG-Structured Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03023"
tags: ["VizDAGuide", "误导图表问答", "DAG监督"]
---

# VizDAGuide: Misleading Chart Question Answering in Compact Vision Language Models via DAG-Structured Supervision

用DAG结构表征中间推理状态并按角色加权监督，在误导性图表问答上优于线性CoT微调。

[阅读原文](https://arxiv.org/abs/2611.03023)

## 内容

arXiv:2611.03023v1 Announce Type: new
Abstract: Misleading charts can lead vision-language models to conclusions that conflict with underlying data. Existing work focuses on inference-time strategies, while training-time supervision remains less explored. We present VizDAGuide, a DAG-structured supervision method for misleading-chart question answering. The method represents intermediate reasoning states and their dependencies as a directed acyclic graph, assigns supervision weights according to their roles, and serializes the graph into a unified training target for open-ended and multiple-choice QA with single-pass inference. Experiments on two benchmarks across Qwen3-VL and InternVL3.5 models show improvements over a content- and weight-matched Linear CoT-SFT baseline on both answer formats. Process-level evaluation shows gains in grounding and operation execution, while ablations indicate that dependency structure and weighted supervision are most effective when combined. These results support DAG-structured weighted supervision for misleading-chart question answering.
