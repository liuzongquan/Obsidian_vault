---
title: "What Makes Good Instruction-Tuning Data? An In-Context Learning Perspective"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.25132"
tags: ["指令微调", "数据选择", "上下文影响"]
---

# What Makes Good Instruction-Tuning Data? An In-Context Learning Perspective

提出基于加权上下文影响的指令数据选择框架wICI，在有限数据预算下持续优于基线。

[阅读原文](https://arxiv.org/abs/2604.25132)

## 内容

arXiv:2604.25132v2 Announce Type: replace
Abstract: Instruction-tuning datasets often contain substantial redundancy and low-quality samples, necessitating effective data selection methods. We propose an instruction data selection framework based on weighted in-context influence (wICI), which measures how effectively each candidate example reduces instruction-following difficulty for semantically related peers. Through systematic experiments, we address three key questions: what constitutes effective instruction tuning data from an in-context perspective, whether sample difficulty correlates with in-context influence, and how in-context influence translates to instruction tuning effectiveness. Experiments across multiple models and benchmarks demonstrate that our method consistently outperforms existing baselines under constrained data budgets, while empirically showing that sample difficulty negatively correlates with in-context influence.
