---
title: "How to Evaluate When You Don't Know How to Evaluate? Choosing Reliable Setups for Base Language Model Benchmarking"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19185"
tags: ["预训练评测", "评测设置", "中间检查点"]
---

# How to Evaluate When You Don't Know How to Evaluate? Choosing Reliable Setups for Base Language Model Benchmarking

研究8个评测设计维度，以单调性、非随机性和排名一致性为元指标，在26个2B单语模型和3个7B以上模型上给出评测设置的选择建议。

[阅读原文](https://arxiv.org/abs/2610.19185)

## 内容

arXiv:2610.19185v1 Announce Type: new
Abstract: Evaluation of large language models (LLMs) remains largely pre-scientific: it involves many design decisions, with little guidance on how to make them. These choices can substantially affect measured performance and, consequently, decisions about subsequent pretraining. To identify effective evaluation setups, we investigate 8 aspects, such as task formulation or the number of in-context examples. We compare the setups using three widely-used signal criteria, repurposed as normative meta-measures: monotonicity, non-randomness, and ranking consistency of the evaluation scores across intermediate checkpoints. In an early pretraining scenario, we evaluate these setups on 26 monolingual 2B-parameter models trained on different types of data, using 80 tasks in four languages. We also examine the setups on three larger LLMs ($\geq$7B) in the same four languages and explore how the preferred setups change with model scale. Our results yield concrete recommendations: some choices, such as the use of multiple prompts, are consistently useful, whereas others, such as task formulation, depend on model scale. More generally, our framework serves as a recipe for the choice of evaluation setups in new scenarios.
