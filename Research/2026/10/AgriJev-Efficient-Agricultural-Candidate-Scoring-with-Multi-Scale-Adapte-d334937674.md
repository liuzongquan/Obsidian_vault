---
title: "AgriJev: Efficient Agricultural Candidate Scoring with Multi-Scale Adapted Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19478"
tags: ["AgriJev", "农业候选评分", "Qwen3.5适配"]
---

# AgriJev: Efficient Agricultural Candidate Scoring with Multi-Scale Adapted Models

构建AgriJev系列适配Qwen3.5模型（0.8B至9B），以单一前向返回农业候选评分与相对概率，AgriJev-9B在17个外部测试视图上平均准确率75.44%。

[阅读原文](https://arxiv.org/abs/2610.19478)

## 内容

arXiv:2610.19478v1 Announce Type: new
Abstract: Agricultural systems make decisions over heterogeneous entity types, textual judgments, and knowledge-question options. Generating a textual answer adds decoding and extraction steps to decisions that ultimately require a candidate choice. We introduce AgriJev, a family of adapted Qwen3.5 models at 0.8B, 2B, 4B, and 9B. A shared interface conditions on agricultural text, a judgment question, and candidate definitions, returning scores and relative probabilities in one forward call. We prepare source-aware training records and frozen evaluations from existing agricultural resources, retaining original groups and annotation provenance. Comparisons include original Qwen3.5 models and matched agricultural SFT models, both evaluated through native answer generation. Across 17 external test views, AgriJev-9B reaches 75.44% mean accuracy, exceeding the original and SFT generators by 5.89 and 3.79 percentage points. It outperforms the original generator on 13 views and narrows the mean gap to hosted Jev 1.13.0. On a fixed A100 workload, its median scoring latency is approximately half that of same-scale answer generation. Task-dependent gains and failures characterize a practical choice among agricultural model weights and inference contracts.
