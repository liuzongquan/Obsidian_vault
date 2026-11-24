---
title: "ArgGYM: A Procedural, Engine-Verified Benchmark for Structured Defeasible Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38409"
tags: ["ArgGYM", "可废止推理", "RLVR"]
---

# ArgGYM: A Procedural, Engine-Verified Benchmark for Structured Defeasible Reasoning

提出可废止推理基准与RLVR训练环境ArgGYM，含1440个经符号论证引擎验证的实例，训练Qwen3.5-4B使完整任务成功率翻倍。

[阅读原文](https://arxiv.org/abs/2609.38409)

## 内容

arXiv:2609.38409v2 Announce Type: replace
Abstract: Recent progress in large language model reasoning has been driven by benchmarks and reinforcement learning environments with automatically verifiable rewards, particularly in mathematics, code, and formal logic. These settings make model accuracy easier to evaluate and optimize, but it remains unclear how far success under fixed problem specifications and stable evaluation criteria transfers to reasoning outside such domains. Real-world reasoning often proceeds under incomplete and revisable information: conclusions may be supported provisionally, defeated by counter-evidence, reinstated by further arguments, or revised when stronger reasons become available. Reasoning of this kind is generally referred to as defeasible reasoning. We introduce ArgGYM, a procedural benchmark and RLVR-compatible training environment for structured defeasible reasoning. ArgGYM decomposes this reasoning into twelve tasks and grounds task-specific scoring in a symbolic argumentation engine that computes the formal states used to evaluate model outputs. It includes a frozen benchmark of 1,440 verified instances across fifteen curriculum configurations, two argument preference orderings, and two set orderings, while the same generators and verifiers can produce fresh instances, reducing dependence on static test sets, for both evaluation and verifiable-reward training. On the frozen benchmark, frontier and open-weight models show sharply different reasoning profiles: they can recover substantial parts of structured answers without solving the complete task, and performance declines in later curriculum configurations with longer dependencies and more interacting structures. Training Qwen3.5-4B with ArgGYM's verifiers as rewards more than doubles complete-task success on held-out instances, with the largest gains on constructive tasks.
