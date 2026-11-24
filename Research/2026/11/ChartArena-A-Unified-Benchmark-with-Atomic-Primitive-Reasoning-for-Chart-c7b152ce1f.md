---
title: "ChartArena: A Unified Benchmark with Atomic-Primitive Reasoning for Chart Parsing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.01348"
tags: ["ChartArena", "图表解析", "原子原语"]
---

# ChartArena: A Unified Benchmark with Atomic-Primitive Reasoning for Chart Parsing

提出双语图表解析基准ChartArena与格式无关评测协议，并提出图表原子原语CAP提升结构推理。

[阅读原文](https://arxiv.org/abs/2606.01348)

## 内容

arXiv:2606.01348v4 Announce Type: replace
Abstract: Charts convey dense quantitative and relational information, yet current general chart parsing remains challenging due to fragmented evaluation and limited structural reasoning. Existing benchmarks focus on narrow sub-tasks with inconsistent output formats (e.g., Markdown, CSV, JSON, SVG, code), hindering fair comparison and often overlooking real-world scenarios such as printed or hand-drawn photos. Meanwhile, end-to-end multimodal models tend to learn shallow pixel-to-text mappings without explicit structure understanding, making them fragile under visual variations. To address these issues, we present a unified framework that connects evaluation and modeling. On the evaluation side, we introduce ChartArena, a comprehensive bilingual benchmark covering eight chart families, including both numeric charts (bar, line, pie, radar, box plot, combination) and diagrammatic structures (flowchart, mind map). The dataset is constructed via a human-agent collaborative annotation pipeline, where model-assisted drafts are refined through multi-stage human verification to ensure structural consistency and annotation reliability. Furthermore, we design a format-agnostic evaluation protocol that maps different outputs into two canonical semantic spaces: a normalized triple view and a directed graph view, and evaluates them with structure-aware metrics. On the modeling side, we propose Chart Atomic Primitives (CAP), a lightweight semantic scaffold that introduces structural inductive bias during supervised fine-tuning. By guiding the model to infer structure before generating outputs, CAP leads to more consistent and robust parsing behavior. Extensive experiments show that models trained with CAP mechanism achieve reliable performance on ChartArena. ChartArena is publicly available at https://github.com/pspdada/ChartArena.
