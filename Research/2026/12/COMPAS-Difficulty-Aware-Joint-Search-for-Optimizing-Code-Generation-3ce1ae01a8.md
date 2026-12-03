---
title: "COMPAS: Difficulty-Aware Joint Search for Optimizing Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04336"
tags: ["COMPAS", "代码生成", "LiveCodeBench"]
---

# COMPAS: Difficulty-Aware Joint Search for Optimizing Code Generation

提出难度感知的模型-提示-解码联合搜索COMPAS，LiveCodeBench pass@1从45.9%升至52.8%，成本大降。

[阅读原文](https://arxiv.org/abs/2608.04336)

## 内容

arXiv:2608.04336v2 Announce Type: replace-cross
Abstract: Code generation systems make each LLM call with a model, a prompt, and decoding settings. However, existing optimization methods usually tune only part of these choices or use one fixed configuration for all tasks: global optimizers search one configuration for all tasks, routers choose only a model, and prompt optimizers keep the model and decoding settings fixed. This leaves their joint, group-specific interactions unclear. We therefore examine how these choices interact and observe that prompts and decoding settings interact, tuning effects vary by model, and the best configuration varies by task difficulty. Guided by these observations, we introduce COMPAS (Code-generation Optimization over Models, Prompts, And Decoding Settings), a difficulty-aware method that learns group-specific quality-cost fronts through low-cost model selection and joint prompt-decoding search, then routes each test task to its matching front online without further search. Under a matched search budget on LiveCodeBench, COMPAS improves pass@1 from 45.9% for the best baseline to 52.8% while reducing cost from $36.57 to $4.92. This also transfers to repository-level code generation on SWE-bench, resolving 76.0% of tasks versus 70.0% for the best baseline. Code and the reproducibility artifact are available at https://github.com/gjz78910/COMPAS.
