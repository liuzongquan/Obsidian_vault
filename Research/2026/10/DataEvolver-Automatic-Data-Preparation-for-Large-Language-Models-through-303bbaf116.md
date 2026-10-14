---
title: "DataEvolver: Automatic Data Preparation for Large Language Models through Multi-Level Self-Evolving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.07001"
tags: ["DataEvolver", "数据准备", "自进化"]
---

# DataEvolver: Automatic Data Preparation for Large Language Models through Multi-Level Self-Evolving

提出DataEvolver，通过算子与流水线两级自进化自动构建LLM数据准备流程，下游平均提升约10分。

[阅读原文](https://arxiv.org/abs/2606.07001)

## 内容

arXiv:2606.07001v3 Announce Type: replace-cross
Abstract: High-quality training data is essential to large language models (LLMs) and typically requires extensive and costly manual curation. Automatic data preparation systems support reusable operators and task-driven workflows, yet adapting these workflows to the desired data quality remains challenging. High-quality examples provide a practical specification for guiding this adaptation. We introduce DataEvolver, a data preparation system that automatically constructs pipelines through multi-level self-evolution. At the operator level, it expands the operator library and refines logical plans to resolve dependency conflicts. At the pipeline level, it instantiates these plans into code and uses trial-output feedback to refine the pipeline toward seed-specified quality requirements. Experiments on seven benchmarks show that DataEvolver substantially improves data quality and achieves an average gain of approximately 10 score points in downstream LLM performance compared with training on original data, highlighting new opportunities for the iterative co-evolution of LLMs and data.
