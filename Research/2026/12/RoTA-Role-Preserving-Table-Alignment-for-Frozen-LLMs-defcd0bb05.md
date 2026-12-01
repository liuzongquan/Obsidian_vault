---
title: "RoTA: Role-Preserving Table Alignment for Frozen LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38663"
tags: ["RoTA", "表格问答", "角色对齐"]
---

# RoTA: Role-Preserving Table Alignment for Frozen LLMs

提出RoTA，将表格单元、行、列角色投影为软提示注入冻结LLM，五个表格问答基准提升2.62至5.50分。

[阅读原文](https://arxiv.org/abs/2611.38663)

## 内容

arXiv:2611.38663v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly used for table question answering, but serialized inputs can obscure the cell, row, and column roles that make table values meaningful. Existing table-as-modality methods encode table structure explicitly, yet often compress heterogeneous structural representations into a single table-level token, potentially causing structural role collapse. We propose \textbf{RoTA}, a compact \textbf{Ro}le-preserving \textbf{T}able \textbf{A}lignment interface for frozen LLMs. RoTA separately pools cell, row, and column representations from a hypergraph table encoder, maps them through role-specific projectors, and injects three structural soft prompt tokens. Across five table QA benchmarks, RoTA consistently outperforms the reproduced TAMO baseline, with gains of 2.62--5.50 accuracy points on four accuracy-based datasets and 2.00 BLEU points on FeTaQA. Shared-projector, role-ablation, and text-side perturbation experiments further support the contributions of role separation and role-specific alignment. Overall, preserving structural roles provides a simple and effective interface for table-to-LLM alignment. Our implementation will be open-sourced at https://github.com/DMIRLAB-Group/RoTA.
